# ilogical::format — Serialization Formats

Codec implementations for JSON, TOML, and binary formats. All decode to the common `base::Value` representation.

## JSON

```mire
pub fn json::encode: (v :i64) :str
pub fn json::decode: (s :str) :i64
pub fn json::decode::from::bytes: (data :&ptr, len :i64) :i64
pub fn json::encode::pretty: (v :i64, indent :str) :str
```

## TOML

```mire
pub fn toml::encode: (v :i64) :str
pub fn toml::decode: (s :str) :i64
pub fn toml::get: (doc :i64, path :i64) :i64
pub fn toml::set: (doc :i64, path :i64, value :i64) :i64
pub fn toml::path: (dotted :str) :i64
```

## Binary (length-prefixed, versioned)

```mire
pub fn bin::encode: (v :i64) :i64
pub fn bin::decode: (data :&ptr, len :i64) :i64
pub fn bin::encode::to::ptr: (v :i64, out :&mut ptr, out_len :&mut i64)
pub fn bin::encode::to::hex: (v :i64) :str
```

## Round-trip Conversion

Since all formats decode to the same `base::Value`, you can convert between formats without intermediate strings:

```mire
set json = format::json::encode(value)
set decoded = format::json::decode(json)
set toml = format::toml::encode(decoded)
set bin = format::bin::encode(decoded)
```

## Errors and limits

- **JSON** is written and parsed here, in Mire. A decode failure returns an
  error `Value` carrying the position, line and column; test it with
  `base::is::error`. A trailing token after the document is an error, not
  ignored. `json::encode` of an error value writes `null`.
- **TOML** documents are tables. `toml::encode` of a non-object writes an inline
  fragment, which `toml::decode` will reject; wrap scalars and arrays in an
  object when the output must round-trip. See
  [known limits](../bugs/README.md#toml-documents-are-tables).
- **Binary** is a MessagePack-inspired format private to this package. It is
  versioned by the first byte and is not compatible with MessagePack decoders;
  `bin::decode` returns an error `Value` on a version or tag mismatch.
- None of the codecs stream: the input must be a complete `str` or buffer.
