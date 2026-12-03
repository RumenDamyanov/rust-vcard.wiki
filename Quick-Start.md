## Quick start

```rust
use chrono::NaiveDate;
use rumenx_vcard::{Address, Email, EmailKind, Phone, PhoneKind, VCard, Version};

let mut card = VCard::new();
card.set_version(Version::V4)
    .set_name(Some("Doe"), Some("Ada"), None, Some("Dr"), None)
    .unwrap()
    .add_email(Email {
        address: "ada@example.com".into(),
        kind: Some(EmailKind::Work),
        preferred: true,
    })
    .unwrap()
    .add_phone(Phone {
        number: "+1-415-555-0100".into(),
        kind: Some(PhoneKind::Mobile),
        preferred: false,
    })
    .unwrap()
    .add_address(Address {
        street: "1 Main St".into(),
        extended: Some("Suite 2".into()),
        city: "Sofia".into(),
        region: "SF".into(),
        postal_code: "1000".into(),
        country: "BG".into(),
        kind: None,
        preferred: false,
    })
    .unwrap()
    .set_birthday(NaiveDate::from_ymd_opt(1990, 5, 1).unwrap());

let body = card.to_vcard().unwrap();
```

`body` starts with `BEGIN:VCARD` and uses CRLF. The media type is `VCARD_MIME` (`text/vcard`).

`set_name(None, None, ...)` fails. One of the family name or the given name is enough.
