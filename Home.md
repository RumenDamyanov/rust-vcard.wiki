## rumenx-vcard

`rumenx-vcard` builds vCard 3.0 and 4.0 documents. It checks emails, URLs, and names when you set them. It does not serve HTTP.

This is beta `0.1.0-beta.1`.

Repository: [RumenDamyanov/rust-vcard](https://github.com/RumenDamyanov/rust-vcard)

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Examples](Examples)
- [Serving the file](Serving)
- [Laravel Rust](Laravel-Rust)
- [Development](Development)

### How this crate differs

- Lines use CRLF and fold at 75 octets. The Go package uses LF.
- A family name or a given name is required.
- An anniversary is written only for vCard 4.0.
- A photo is a URL or base64 JPEG text. This crate does not read a file.
- There is no framework adapter.

The other vCard packages are [php-vcard](https://github.com/RumenDamyanov/php-vcard) and [go-vcard](https://github.com/RumenDamyanov/go-vcard). The other Rust crates are [rust-sitemap](https://github.com/RumenDamyanov/rust-sitemap), [rust-feed](https://github.com/RumenDamyanov/rust-feed), [rust-calendar](https://github.com/RumenDamyanov/rust-calendar), and [rust-seo](https://github.com/RumenDamyanov/rust-seo). Each has its own API.
