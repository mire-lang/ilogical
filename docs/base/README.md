# ilogical::base — Core Value Type

The foundation of ilogical: a single dynamic `Value` type that represents all JSON-compatible data plus binary blobs.

## Type System

`Value` is an `i64` handle to a 64-byte heap record. The record layout:

| Offset | Field | Description |
|--------|-------|-------------|
| 0 | kind | Type tag (K::NULL=0, K::BOOL=1, K::INT=2, K::FLOAT=3, K::STRING=4, K::ARRAY=5, K::OBJECT=6, K::BYTES=7, K::ERROR=8, K::DATETIME=9) |
| 8 | integer | Boolean (0/1) or i64 value |
| 16 | float | f64 bit pattern |
| 24 | string | Pointer to managed string |
| 32 | array | Pointer to custom array buffer |
| 40 | object keys | Pointer to custom object buffer |
| 48 | object vals | Same as keys (shared buffer) |
| 56 | length | Byte length for blobs, element count for arrays/objects |

## Constructors

| Function | Signature | Description |
|----------|-----------|-------------|
| `null` | `() :i64` | Null value |
| `bool` | `(b :bool) :i64` | Boolean |
| `int` | `(n :i64) :i64` | Signed 64-bit integer |
| `float` | `(f :f64) :i64` | IEEE 754 double |
| `string` | `(s :str) :i64` | UTF-8 string |
| `error` | `(msg :str) :i64` | Error with message |
| `datetime` | `(s :str) :i64` | TOML date/time value, carried as its source string |
| `array` | `() :i64` | Empty array |
| `object` | `() :i64` | Empty object |
| `blob` | `(data :&ptr, len :i64) :i64` | Binary blob |

## Type Inspection

```mire
pub fn kind: (h :i64) :i64
pub fn is::null: (h :i64) :bool
pub fn is::bool: (h :i64) :bool
pub fn is::int: (h :i64) :bool
pub fn is::float: (h :i64) :bool
pub fn is::string: (h :i64) :bool
pub fn is::array: (h :i64) :bool
pub fn is::object: (h :i64) :bool
pub fn is::bytes: (h :i64) :bool
pub fn is::error: (h :i64) :bool
pub fn is::datetime: (h :i64) :bool
pub fn kind::name: (k :i64) :str
pub fn type::name: (h :i64) :str
```

## Accessors

```mire
pub fn as::bool: (h :i64) :bool
pub fn as::int: (h :i64) :i64
pub fn as::float: (h :i64) :f64
pub fn as::string: (h :i64) :str
pub fn as::bytes::ptr: (h :i64) :ptr
pub fn as::bytes::len: (h :i64) :i64
pub fn as::datetime: (h :i64) :str
```

## Array Operations

Arrays use custom dynamic buffers (not `mire::vec`) to avoid Mire's `bytes::write_u64` bug at offsets 8, 24, 40, 56.

```mire
pub fn array::len: (h :i64) :i64
pub fn array::get: (h :i64, index :i64) :i64
pub fn array::push: (h :i64, item :i64) :i64
pub fn array::concat: (a :i64, b :i64) :i64
```

Array buffer layout: `[capacity: i64][length: i64][data: i64 * capacity]`

Growth strategy: 2x capacity when full (minimum 4).

## Object Operations

Objects use custom dynamic buffers with separate keys/values arrays.

```mire
pub fn object::len: (h :i64) :i64
pub fn object::has: (h :i64, key :&str) :bool
pub fn object::get: (h :i64, key :&str) :i64
pub fn object::key::at: (h :i64, index :i64) :str
pub fn object::value::at: (h :i64, index :i64) :i64
pub fn object::set: (h :i64, key :str, item :i64) :i64
pub fn object::get_default: (h :i64, key :&str, default :i64) :i64
pub fn object::merge: (dst :i64, src :i64) :i64
```

Object buffer layout: `[capacity][length][keys: ptr * cap][values: i64 * cap]`

## Clone & Equality

```mire
pub fn clone: (h :i64) :i64
pub fn equals: (a :i64, b :i64) :bool
```

Deep structural equality with type coercion for int/float.

## Debug Representation

```mire
pub fn to::string: (h :i64) :str
```

Outputs JSON-like format: `null`, `true`/`false`, numbers, strings, `[...]`, `{...}`, `<N bytes>`.

## Growth

`object::set` returns the same handle. When the buffer is full it allocates a
larger one, copies the keys and values, and writes the new pointer back into the
record, so the handle stays valid and the previous buffer is no longer
referenced. Arrays behave the same way through `array::push`.

Both grow by doubling, from an initial capacity of 4. Objects store keys and
values in one allocation: `[capacity][length][keys: ptr * cap][values: i64 * cap]`.

## Implementation notes

- Record access goes through `pal::ptr_add` plus `pal::read_u64` /
  `pal::write_u64`. The package does not depend on how `mire::bytes` handles
  offsets, which keeps the record layout explicit in one place.
- Every operation takes an `i64` handle, not a `&Value`. A `Value` is a plain
  `i64`, so passing it by value is the ownership model: no destructor, no
  reference count, and `clone` is the only way to duplicate a container.
