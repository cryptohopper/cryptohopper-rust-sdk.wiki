# Recipes

Practical, copyable patterns for the `cryptohopper` crate. Every snippet is async — drop into a `#[tokio::main]` binary or the body of an `async fn` and it runs. They use only the public crate surface, never internals.

The SDK is **async**: every resource method is an `async fn` returning `Result<serde_json::Value, cryptohopper::Error>`. Cancellation, deadlines, and concurrency follow standard tokio idioms.

```rust
[dependencies]
cryptohopper = "0.1.0-alpha.1"
tokio        = { version = "1", features = ["full"] }
serde_json   = "1"
```

## Contents

- [Build a client and make a single call](#build-a-client-and-make-a-single-call)
- [Cancel an in-flight request with tokio::select](#cancel-an-in-flight-request-with-tokioselect)
- [Per-call deadlines with tokio::time::timeout](#per-call-deadlines-with-tokiotimetimeout)
- [Wait for a backtest to finish](#wait-for-a-backtest-to-finish)
- [Find every open position across all your hoppers](#find-every-open-position-across-all-your-hoppers)
- [Fan out with for_each_concurrent](#fan-out-with-for_each_concurrent)
- [Match on typed error codes](#match-on-typed-error-codes)
- [Fail fast on auth errors, retry on transient ones](#fail-fast-on-auth-errors-retry-on-transient-ones)
- [Bring your own reqwest::Client](#bring-your-own-reqwestclient)
- [Disable the SDK's built-in retry and handle 429 yourself](#disable-the-sdks-built-in-retry-and-handle-429-yourself)
- [Tighten timeouts for short-lived workers](#tighten-timeouts-for-short-lived-workers)

## Build a client and make a single call

```rust
use cryptohopper::Client;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let ch = Client::builder()
        .api_key(std::env::var("CRYPTOHOPPER_TOKEN")?)
        .build()?;

    let me = ch.user.get().await?;
    println!("{}", me["email"]);
    Ok(())
}
```

`Client` is `Arc`-backed internally, so cloning is cheap — share one across tasks and modules without worrying.

## Cancel an in-flight request with tokio::select

```rust
use tokio::time::{sleep, Duration};

let cancel = tokio::time::sleep(Duration::from_secs(2));
tokio::pin!(cancel);

tokio::select! {
    res = ch.hoppers.list(None) => {
        let hoppers = res?;
        println!("{} hoppers", hoppers.as_array().map(|a| a.len()).unwrap_or(0));
    }
    _ = &mut cancel => {
        println!("cancelled — request still in flight on the wire, but we don't care");
    }
}
```

Note: `tokio::select!` aborts the future at the next `.await` — the in-flight HTTP request continues on the wire until the connection drops. For a *graceful* cancel, see the timeout recipe below — `tokio::time::timeout` propagates cancellation through `reqwest`.

## Per-call deadlines with tokio::time::timeout

The SDK's `.timeout(d)` builder sets the *default* per-request deadline. For a one-off shorter deadline:

```rust
use tokio::time::{timeout, Duration};

let res = timeout(
    Duration::from_secs(3),
    ch.exchange.ticker(&serde_json::json!({"exchange": "binance", "market": "BTC/USDT"})),
).await;

match res {
    Ok(Ok(ticker))   => println!("BTC/USDT last: {}", ticker["last"]),
    Ok(Err(api_err)) => return Err(api_err.into()),
    Err(_elapsed)    => println!("ticker timed out — back off and retry later"),
}
```

`tokio::time::timeout` returns `Result<Result<T, E>, Elapsed>` — the outer `Err` means deadline hit, the inner `Err` is a real API error.

## Wait for a backtest to finish

Backtests run async on the server. `create` returns immediately with an ID; you poll `get` until `status` is terminal.

```rust
use tokio::time::{interval, Duration};
use serde_json::Value;
use cryptohopper::{Client, Error};

async fn run_backtest(
    ch: &Client,
    hopper_id: &str,
    from_date: &str,
    to_date: &str,
) -> Result<Value, Error> {
    let bt = ch.backtest.create(&serde_json::json!({
        "hopper_id": hopper_id,
        "start_date": from_date,
        "end_date": to_date,
    })).await?;

    let id = bt["id"].as_str().or_else(|| bt["id"].as_i64().map(|i| Box::leak(i.to_string().into_boxed_str()) as &str)).unwrap();

    let mut tick = interval(Duration::from_secs(5));
    tick.tick().await; // skip immediate first tick

    loop {
        tick.tick().await;
        let cur = ch.backtest.get(id).await?;
        match cur["status"].as_str() {
            Some("completed") | Some("failed") => return Ok(cur),
            _ => continue,
        }
    }
}
```

Backtests have their own rate bucket (1 request per 2 seconds). 5-second polling stays well clear.

## Find every open position across all your hoppers

Sequential — one request per hopper. Simple, no concurrency.

```rust
let hoppers = ch.hoppers.list(None).await?;
let arr = hoppers.as_array().ok_or("expected array")?;

for h in arr {
    let id = h["id"].to_string();
    let positions = ch.hoppers.positions(&id).await?;
    if let Some(ps) = positions.as_array() {
        for p in ps {
            println!("{} (#{}): {} {} @ {}", h["name"], h["id"], p["amount"], p["coin"], p["rate"]);
        }
    }
}
```

For 50+ hoppers, parallelise with `for_each_concurrent` (next recipe).

## Fan out with for_each_concurrent

```rust
use futures::stream::{self, StreamExt};

let hoppers = ch.hoppers.list(None).await?;
let arr = hoppers.as_array().cloned().unwrap_or_default();

stream::iter(arr)
    .for_each_concurrent(10, |h| {
        let ch = ch.clone(); // Arc clone is cheap
        async move {
            let id = h["id"].to_string();
            match ch.hoppers.positions(&id).await {
                Ok(positions) => {
                    if let Some(ps) = positions.as_array() {
                        println!("hopper {}: {} positions", h["id"], ps.len());
                    }
                }
                Err(e) => eprintln!("hopper {}: {}", h["id"], e),
            }
        }
    })
    .await;
```

`for_each_concurrent(10, ...)` caps in-flight requests at 10 — keeps the `normal` rate bucket (30 req/min) from being saturated even with many hoppers.

## Match on typed error codes

```rust
use cryptohopper::{Error, ErrorCode};

match ch.hoppers.get("999999999").await {
    Ok(h) => println!("got: {}", h),
    Err(e) => match e.code {
        ErrorCode::NotFound => println!("no such hopper"),
        ErrorCode::Unauthorized | ErrorCode::Forbidden => {
            eprintln!("auth problem; IP server saw: {:?}", e.ip_address);
        }
        ErrorCode::RateLimited => {
            eprintln!("rate limited; retry after {:?}ms", e.retry_after_ms);
        }
        ErrorCode::Other(ref s) => eprintln!("unknown code from server: {}", s),
        _ => return Err(e.into()),
    },
}
```

`ErrorCode::Other(String)` covers server codes the SDK doesn't know yet — pattern-match on it for forward compatibility.

## Fail fast on auth errors, retry on transient ones

The SDK auto-retries 429s. For 5xx and network errors you may want a tighter retry. Auth errors should *never* be retried.

```rust
use std::future::Future;
use tokio::time::{sleep, Duration};
use cryptohopper::{Error, ErrorCode};

async fn with_retry<F, Fut, T>(mut f: F, max_attempts: u32) -> Result<T, Error>
where
    F: FnMut() -> Fut,
    Fut: Future<Output = Result<T, Error>>,
{
    for attempt in 0..max_attempts {
        match f().await {
            Ok(v) => return Ok(v),
            Err(e) => {
                let fatal = matches!(
                    e.code,
                    ErrorCode::Unauthorized
                        | ErrorCode::Forbidden
                        | ErrorCode::NotFound
                        | ErrorCode::ValidationError
                );
                if fatal || attempt + 1 == max_attempts {
                    return Err(e);
                }
                sleep(Duration::from_millis(500 * (1 << attempt))).await;
            }
        }
    }
    unreachable!()
}

let me = with_retry(|| ch.user.get(), 3).await?;
```

## Bring your own reqwest::Client

```rust
use reqwest::Client as Reqwest;
use std::time::Duration;

let custom = Reqwest::builder()
    .user_agent("my-service/1.2.3")
    .timeout(Duration::from_secs(0)) // let the SDK manage timeouts
    .pool_max_idle_per_host(50)
    .build()?;

let ch = cryptohopper::Client::builder()
    .api_key(std::env::var("CRYPTOHOPPER_TOKEN")?)
    .http_client(custom)
    .build()?;
```

Wrap your client in `tracing` middleware for OpenTelemetry, or set `Reqwest::builder().proxy(...)` for HTTP proxies.

## Disable the SDK's built-in retry and handle 429 yourself

```rust
let ch = cryptohopper::Client::builder()
    .api_key(std::env::var("CRYPTOHOPPER_TOKEN")?)
    .max_retries(0)
    .build()?;

if let Err(e) = ch.hoppers.list(None).await {
    if e.code == ErrorCode::RateLimited {
        eprintln!("rate limited; server says wait {:?}ms", e.retry_after_ms);
        // your custom queue / circuit breaker / etc.
    } else {
        return Err(e.into());
    }
}
```

Useful when you have your own queue, want exact backoff control, or are running inside something that already does retries (a job runner, a workflow engine).

## Tighten timeouts for short-lived workers

In an AWS Lambda (15s) or other short-lived worker, the default 30-second SDK timeout outlives the invocation, leading to confusing "function killed" errors instead of clean SDK timeouts.

```rust
use std::time::Duration;

let ch = cryptohopper::Client::builder()
    .api_key(std::env::var("CRYPTOHOPPER_TOKEN")?)
    .timeout(Duration::from_secs(8))   // ~half your function budget
    .max_retries(1)                    // leave room for one retry
    .build()?;
```

A `cryptohopper::Error` with `code == ErrorCode::Timeout` is much easier to handle than a process kill.

## See also

- [[Getting Started|Getting-Started]]
- [[Authentication]]
- [[Error Handling|Error-Handling]]
- [[Rate Limits|Rate-Limits]]
- [docs.rs reference](https://docs.rs/cryptohopper)
