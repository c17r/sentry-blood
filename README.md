# sentry-blood

An unofficial Sentry error reporting SDK for [Blood](https://github.com/anomalyco/blood) 0.0.27. Capture handled errors and messages, attach request and user context, and send [Sentry envelopes](https://develop.sentry.dev/sdk/foundations/envelopes/) on a background worker.

**Experimental.** [Blood's HTTP package](https://github.com/anomalyco/blood/blob/v0.0.27/pkg/http/package.blood) warns that its TLS implementation is unaudited and advises against production use. This SDK uses that implementation for live HTTPS requests.

## Try it

From the repository root, with Blood 0.0.27 installed, run

```sh
blood pkg fetch --frozen
blood test --frozen
blood run basic.main
```

With no `SENTRY_DSN`, the [example](examples/basic/main.blood) exits without sending anything. Set `SENTRY_DSN` to the HTTPS DSN of a test project and run it again to submit one simulated `OutOfStock` error. On success it prints the event ID you can search for in Sentry. The tests use an in-memory HTTP client and need no DSN.

`blood test --frozen` includes a deterministic scheduler test that Blood runs in its VM. For native instrumentation use `blood test --frozen --skip-tag vm --asan` or `blood test --frozen --skip-tag vm --tsan`.

## Use it in an application

For local development, add the SDK directory as a member of your Blood workspace alongside your application. For example, if this checkout is in `sdk/` and your application is in `app/`, use this `workspace.blood` at their common parent.

```blood
Workspace {
    members: ["app", "sdk"]
    toolchain: "0.0.27"
    grants: [
        Grant { source: .Blood, via: ["http", "schedule"], caps: [.Clock] }
        Grant { source: .Blood, via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

Add these entries to the application's `deps` in [package.blood](examples/basic/package.blood), then run `blood pkg lock` from the workspace root.

```blood
Dep { name: "sentry", caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler] }
Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
Dep { name: "tls", source: .Blood, caps: [.Fs] }
```

Create a client once at startup. Install the hub inside `client.run` so application code can report through `sentry.Hub`. The TLS and HTTP layers belong outside that block so the worker can use them. Provide `tls.Unaudited`, Blood's own TLS implementation, once in `main`: its connections only work inside the `provide` block that opened them.

```blood
namespace basic

fn work() needs { sentry.Hub } {
    sentry.Hub.set_tag("component", "jobs")
    let _ = sentry.Hub.capture_message("Job completed", .Info)
}

pub fn main() -> u8 {
    provide { tls.Unaudited, http.Client.Host } {
        let client = sentry.Client.new(sentry.Options.from_env()) ?? return 1
        defer client.close()
        client.run() {
            provide { sentry.Filter.None, sentry.Hub.Live(client) } { work() }
        }
        0
    }
}
```

`Options.from_env()` reads `SENTRY_DSN`, `SENTRY_RELEASE` and `SENTRY_ENVIRONMENT`. An empty DSN disables reporting. A malformed DSN fails client creation. The HTTP timeout must be positive. A zero shutdown timeout lets the current request finish and discards queued events. Set fields directly on [Options](src/options.blood) to override the environment, change the sample rate, or adjust the queue and timeouts.

## Report an error

Use `sentry.Hub.capture_error(err)` in a catch block. To report a failure while propagating it, wrap the result with `sentry.Hub.report(try load_item())?`. Successful results pass through unchanged. Report each failure at one boundary to avoid duplicate issues.

The SDK uses `std.Show` for error details and infers a type from derived output. A custom error formatter can include paths and other private data. For explicit grouping, construct a [sentry.Event](src/event.blood) with `exceptions` ordered from root cause to outer error, or set `fingerprint`, then call `sentry.Hub.capture(move event)`. Automatic crash interception, stack traces, and performance transactions are outside this version's scope.

## Scope and privacy

Use a scope for data that belongs to one operation. It is restored on return or failure.

```blood
sentry.Hub.with_scope() {
    sentry.Hub.set_transaction("checkout")
    sentry.Hub.set_user(.Some(sentry.User { id: "42" }))
    sentry.Hub.set_extra("attempt", .Uint(2))
    sentry.Hub.add_breadcrumb(sentry.Breadcrumb { category: "cart", message: "Checking stock" })
    let _ = sentry.Hub.capture_message("Stock check timed out", .Warning)
}
```

- Outside a pushed scope, updates affect the global scope. A forked job starts there. To pass it the current context, copy `sentry.Hub.scope()` before forking and use `sentry.Hub.with_scope_from` in the child.
- Error details, log fields, paths and explicitly supplied metadata can contain sensitive values. Replace `sentry.Filter.None` with a [Filter](src/hub.blood) layer to edit or drop breadcrumbs and fully assembled events. Returning `.None` drops the item. Keep filters free of capture calls and logging through `LogSink` to prevent recursion. See [the filter test](src/integration_tests.blood).
- Scope breadcrumbs precede event breadcrumbs. The newest entries survive the configured limit, which defaults to 100. When building events directly, repeated keys use their last value. The typed `trace` field takes precedence over a context named `trace`.
- For code that should run without capture, provide `sentry.Hub.Null`.

## Optional integrations

**Structured logging.** Add `sentry.LogSink(sentry.LogSink.Options {})` after the hub, with an outer `std.Log` provider such as `std.Log.Null`. By default, info and warning records become breadcrumbs. Errors become events with structured fields and any active trace IDs. Use `LogSink.Options { capture_events: false }` for breadcrumbs only. Records still pass to the outer logger.

**HTTP servers.** Provide your `http.App` after the hub, then wrap it with `sentry.HttpApp(sentry.HttpApp.Options {})`. Each request gets its own scope and route name. A 5xx response generates an error unless the handler attempted capture, even if sampling, filtering or queue capacity caused the event to be dropped. A child job that inherits the request through `Hub.with_scope_from` also counts if it attempts capture before the handler returns. Custom hub layers should track this via `capture_attempted()` separately from `last_event_id()`. The middleware records the path and selected headers. Query strings and forwarding IP headers require `send_default_pii: true`. It never copies request bodies, cookies, or authorization headers. See [the HTTP test](src/integration_tests.blood) for the layer order.

## Delivery

- `Hub.Live` uses the surrounding `http.Client` provider. With the usual `PoolTasks` scheduler the worker sends events in the background. Cancelling an enclosing scope leaves the worker available for cleanup events until the body of `client.run` exits. If the scheduler has to run the worker inline, or when running under Blood’s VM, the capturing task drains the queue synchronously and can wait for HTTP.
- A returned event ID means the queue accepted the event. Use `client.sent()`, `client.discarded()` and `client.last_error()` to inspect delivery. A full queue drops new events. The default capacity is 100.
- `sentry.Hub.flush(std.time.millis(2000))` waits for pending events to be sent or dropped. A false result means the wait timed out. Run each client once. On return or failure the worker drains for up to two seconds by default, plus any request already in flight. Always close the client afterward.
- The worker compresses envelopes of at least 1 KiB, respects [rate limits](https://develop.sentry.dev/sdk/foundations/transport/rate-limiting/) and skips retries. There is no disk buffer or automatic payload truncation. Keep attachments to the event such as extra data small, or trim them in your filter. Set `send_client_reports: false` to disable [aggregate loss reports](https://develop.sentry.dev/sdk/telemetry/client-reports/).

### Private Sentry servers

`http.Client.Host` requires HTTPS and public addresses. For a private HTTPS instance, use Blood’s streaming client so the SDK can read the status and rate limits before the response body. Replace `provide { tls.Unaudited, http.Client.Host }` in the startup example with the following provider list.

```blood
provide {
    tls.Unaudited,
    std.sys.Host,
    std.tasks.PoolTasks,
    http.DnsLookup,
    http.Client.Reactor(http.ClientReactorConfig { allow_private_ips: true })
}
```

Use a trusted DSN. The private address setting applies to every request through that provider, so keep unrelated requests on a separate client.

If you use `http.ClientFetch(client.fetch_config(true))`, which also needs a TLS layer, Blood buffers the response before returning the headers. A truncated response or one exceeding the SDK’s 64 KiB response limit can hide the HTTP status and rate limits. The SDK records a network error when that happens. This configuration also allows cleartext for an HTTP DSN.
