# ilogical::web — HTTP Client & Types

## HTTP Methods

```mire
pub fn METHOD::GET: () :i64
pub fn METHOD::POST: () :i64
pub fn METHOD::PUT: () :i64
pub fn METHOD::DELETE: () :i64
pub fn METHOD::PATCH: () :i64
pub fn METHOD::HEAD: () :i64
pub fn METHOD::OPTIONS: () :i64

pub fn method::name: (m :i64) :str
pub fn method::from::str: (s :str) :i64
```

The methods are nullary functions, not `cons` constants: Mire cannot read a
`cons` through a dotted path.

## Headers

```mire
pub fn headers::new: () :i64
pub fn headers::set: (h :i64, name :str, value :str) :i64
pub fn headers::get: (h :i64, name :str) :str
pub fn headers::has: (h :i64, name :str) :bool
pub fn headers::remove: (h :i64, name :str) :i64
pub fn headers::count: (h :i64) :i64
pub fn headers::key::at: (h :i64, index :i64) :str
pub fn headers::value::at: (h :i64, index :i64) :str
```

Headers are `base::Value` objects (string-to-string map).

## Request

```mire
pub fn request::new: (method :i64, url :i64) :i64
pub fn request::method: (req :i64) :i64
pub fn request::url: (req :i64) :i64
pub fn request::headers: (req :i64) :i64
pub fn request::body: (req :i64) :i64
pub fn request::set::headers: (req :i64, h :i64) :i64
pub fn request::set::body: (req :i64, body :i64) :i64
pub fn request::set::header: (req :i64, name :str, value :str) :i64
```

Request struct: `[method][url][headers][body]`

## Response

```mire
pub fn response::new: (status :i64) :i64
pub fn response::status: (resp :i64) :i64
pub fn response::headers: (resp :i64) :i64
pub fn response::body: (resp :i64) :i64
pub fn response::set::headers: (resp :i64, h :i64) :i64
pub fn response::set::body: (resp :i64, body :i64) :i64
pub fn response::set::header: (resp :i64, name :str, value :str) :i64
```

Response struct: `[status][headers][body]`

## Client

```mire
pub fn client::new: (base_url :str) :i64
pub fn client::base::url: (client :i64) :i64
pub fn client::timeout: (client :i64) :i64
pub fn client::set::timeout: (client :i64, millis :i64) :i64
pub fn client::set::default::header: (client :i64, name :str, value :str) :i64
```

A client carries configuration only. This package does not send requests;
transport lives in `kioto::net`, so a program builds the request here and hands
it to `kioto` to execute. See
[known limits](../bugs/README.md#no-http-transport).

## Cookies

```mire
pub fn cookie::parse: (header :str) :i64
pub fn cookie::serialize: (cookie :i64) :str
pub fn cookie::jar::new: () :i64
pub fn cookie::jar::add: (jar :i64, cookie :i64) :i64
pub fn cookie::jar::get: (jar :i64, name :str) :i64
pub fn cookie::jar::remove: (jar :i64, name :str) :i64
```

A cookie is `[name][value][attributes]`; attributes are a string-to-string
object. `cookie::parse` accepts a `Cookie:` header value and returns a cookie
value.

## Implementation

Everything on this page is pure Mire over `base::Value`. The structures are
plain objects, so a caller can inspect them with `base::object::get` or
serialize them with `ilogical::format`. There is no PAL call and no transport.
