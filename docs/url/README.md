# ilogical::url — URL Parsing & Manipulation

## Parsing

```mire
pub fn parse: (s :str) :i64
pub fn parse::with::base: (s :str, base :i64) :i64
```

Returns a `base::Value` object handle. A URL is not a bespoke struct; it is an
object with the keys below, so `base::object::get` works on it like on any other
value.

## Building

```mire
pub fn build: () :i64
pub fn set::scheme: (url :i64, scheme :str) :i64
pub fn set::host: (url :i64, host :str) :i64
pub fn set::port: (url :i64, port :i64) :i64
pub fn set::path: (url :i64, path :str) :i64
pub fn set::query: (url :i64, query :i64) :i64
pub fn set::fragment: (url :i64, fragment :str) :i64
```

## Query Parameters

```mire
pub fn query::parse: (s :str) :i64
pub fn query::stringify: (params :i64) :str
pub fn query::get: (params :i64, key :str) :str
pub fn query::set: (params :i64, key :str, value :str) :i64
pub fn query::remove: (params :i64, key :str) :i64
```

Query params are `base::Value` objects.

## Resolution

```mire
pub fn resolve: (base :i64, relative :i64) :i64
pub fn resolve::str: (base :str, relative :str) :str
```

RFC 3986 compliant relative resolution.

## Serialization

```mire
pub fn to::string: (url :i64) :str
pub fn scheme: (url :i64) :str
pub fn host: (url :i64) :str
pub fn port: (url :i64) :i64
pub fn path: (url :i64) :str
pub fn query: (url :i64) :i64
pub fn fragment: (url :i64) :str
```

## URL value

| Key | Type | Default |
|-----|------|---------|
| `scheme` | string | `""` |
| `host` | string | `""` |
| `port` | int | `0` |
| `path` | string | `""` |
| `query` | object | empty |
| `fragment` | string | `""` |

`parse` fills the same keys, and `to::string` reads them back. A missing port is
`0`; a query is always an object, empty when the URL has no `?`.
