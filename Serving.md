## Serving the file

`to_vcard` returns a `String`. The content type is `text/vcard`.

### Write a file

```rust
std::fs::write("ada.vcf", card.to_vcard()?)?;
```

### Axum

Axum is not a dependency of this crate. An application on Axum 0.7 or 0.8 can return the card with a download name:

```rust
use axum::routing::get;
use axum::Router;
use rumenx_vcard::VCARD_MIME;

async fn contact() -> impl axum::response::IntoResponse {
    let body = sample().to_vcard().unwrap_or_else(|error| error.to_string());
    (
        [
            ("content-type", VCARD_MIME),
            ("content-disposition", "attachment; filename=\"ada.vcf\""),
        ],
        body,
    )
}

fn app() -> Router {
    Router::new().route("/ada.vcf", get(contact))
}
```

A Laravel Rust route is on [Laravel Rust](Laravel-Rust).
