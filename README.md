This project implements a small parser for the HTTP Forwarded header, as defined in [RFC 7239 Section 4](https://www.rfc-editor.org/rfc/rfc7239#section-4).

[![CI](https://github.com/Roguelazer/rust-forwarded-header-value/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Roguelazer/rust-forwarded-header-value/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/forwarded-header-value.svg)](https://crates.io/crates/forwarded-header-value)
[![docs.rs](https://docs.rs/forwarded-header-value/badge.svg)](https://docs.rs/forwarded-header-value/)

It supports multiple levels of forwarding, and both IPv4 and IPv6.

## Example

If you're using the Axum Rust framework, you could do something like the following:

```rust
use axum::{
    Router,
    http::{HeaderMap, header},
    routing::get,
};
use forwarded_header_value::ForwardedHeaderValue;

async fn handle_get(headers: HeaderMap) -> impl axum::response::IntoResponse {
    let forwarded = headers
        .get(header::FORWARDED)
        .and_then(|s| s.to_str().ok())
        .and_then(|s| s.parse::<ForwardedHeaderValue>().ok());

    if let Some(forwarded) = forwarded {
        format!("Remote address is {:?}", forwarded.proximate().forwarded_for)
    } else {
        "Forwarded header not provided".to_string()
    }
}

#[tokio::main]
async fn main() {
    let app = Router::new().route("/", get(handle_get));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:9002").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

This work is licensed under the ISC License, a copy of which can be found at [LICENSE.txt](LICENSE.txt).
