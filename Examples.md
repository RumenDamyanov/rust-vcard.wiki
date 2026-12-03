## Examples

### Organization, URL, and note

```rust
use rumenx_vcard::{Organization, Url, UrlKind};

card.set_organization(Organization {
    name: "Rumenx".into(),
    department: Some("Lab".into()),
    title: Some("Engineer".into()),
    role: None,
})?
.add_url(Url {
    href: "https://example.com".into(),
    kind: Some(UrlKind::Work),
    preferred: true,
})?
.set_note("Keeps a notebook.")?;
```

`ORG` joins the name and department with `;`. A title can be set when the organization name is empty. A department cannot.

### Photo

```rust
use rumenx_vcard::Photo;

card.set_photo(Photo::Uri("https://example.com/ada.jpg".into()))?;
card.set_photo(Photo::JpegBase64("abc+/=".into()))?;
```

The URI form writes `PHOTO;VALUE=uri`. The base64 form writes `PHOTO;ENCODING=b;TYPE=JPEG`. Characters outside the base64 alphabet are rejected. This crate does not open a file.

### Anniversary

```rust
card.set_version(rumenx_vcard::Version::V4)
    .set_anniversary(chrono::NaiveDate::from_ymd_opt(2010, 6, 2).unwrap());
```

vCard 3.0 keeps the date and leaves `ANNIVERSARY` out of the text. vCard 4.0 writes it.

### A custom property

```rust
card.add_property("x-workshop", "lathe")?;
```

The name is written in uppercase and must start with `X-`.
