# ilogical::encoding — Base64, Hex, Percent Encoding

## Base64

```mire
pub fn base64::encode: (data :&ptr, len :i64) :str
pub fn base64::decode: (s :str) :i64
pub fn base64::decode::to::ptr: (s :str, out :&mut ptr, out_len :&mut i64)
pub fn base64::url::encode: (data :&ptr, len :i64) :str
pub fn base64::url::decode: (s :str) :i64
```

Standard and URL-safe (RFC 4648) variants.

## Hex

```mire
pub fn hex::encode: (data :&ptr, len :i64) :str
pub fn hex::decode: (s :str) :i64
pub fn hex::decode::to::ptr: (s :str, out :&mut ptr, out_len :&mut i64)
```

Uppercase hex output.

## Percent (URL) Encoding

```mire
pub fn percent::encode: (s :str) :str
pub fn percent::decode: (s :str) :str
```

RFC 3986 compliant. Encodes all except alphanumeric, `-`, `.`, `_`, `~`.

## Implementation

Pure Mire, over `mire::bytes` and `mire::aux::pal`. There is no PAL codec call:
the base64, hex and percent alphabets are built in `ilogical` itself, so the
result is the same in every runtime tier.

Decoding returns an `i64` handle to a byte value; read it with
`base::as::bytes::ptr` and `base::as::bytes::len`. Use the `_to_ptr` variants
(`base64::decode::to::ptr`, `base64::url::decode::to::ptr`, `hex::decode::to::ptr`) when
the caller wants the raw pointer and length without wrapping them in a value.
