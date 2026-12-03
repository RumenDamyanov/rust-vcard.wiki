## Laravel Rust

[Laravel Rust](https://laravel.com/rust) 0.1 is a separate framework. `rumenx-vcard` does not depend on it. Add the beta to the application:

```toml
[dependencies]
rumenx-vcard = "0.1.0-beta.1"
```

The handler follows the [responses](https://laravel.com/rust/docs/responses) guide. It returns the vCard text and sets the content type and file name.

```rust
use laravel::prelude::*;
use rumenx_vcard::VCARD_MIME;

pub async fn show() -> Response {
    sample()
        .to_vcard()
        .expect("card")
        .with_header("content-type", VCARD_MIME)
        .with_header("content-disposition", "attachment; filename=\"ada.vcf\"")
}
```

Register it from `src/routes/web.rs`:

```rust
use laravel::prelude::*;

pub fn routes(route: &mut Router) {
    route.get("/ada.vcf", crate::http::handlers::vcard::show);
}
```

A published adapter would be a later crate. It would depend on `laravel-rust` with `default-features = false` and register the route from a `ServiceProvider`, as described in the [package guide](https://laravel.com/rust/docs/packages). This beta does not ship that adapter.
