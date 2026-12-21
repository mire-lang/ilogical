# ilogical::schema — Schema Definition & Validation

Define structural schemas for Values and validate data against them.

## Schema Types

| Function | Description |
|----------|-------------|
| `any()` | Accepts any value |
| `type::schema(name)` | Exact type match (null, bool, int, float, string, array, object, bytes, error) |
| `object::schema()` | Object with defined fields |
| `array::schema(item)` | Array with uniform item schema |
| `union::schema(schemas)` | One of multiple schemas |
| `int::range(min, max)` | Integer range schema |
| `float::range(min, max)` | Float range schema |

## Object Fields

```mire
pub fn object::field: (schema :i64, name :str, field_schema :i64, required :bool) :i64
```

Fields store child schema + required flag.

## Validation

```mire
pub fn validate: (schema :i64, value :i64) :i64
pub fn validate::all: (schema :i64, value :i64) :vec[str]
```

Returns `0` for valid, error handle for invalid. `validate::all` returns every
failure as a vector of strings instead of the first one only.

Validation rules:
- `any`: Always passes
- `type`: Exact type match
- `object`: All required fields present, all fields match their schemas
- `array`: All items match item schema
- `union`: At least one variant matches
- `int::range`, `float::range`: The value must be a number inside `[min, max]`

There is no custom-validator schema. Application-specific rules are checked by
walking the value after the structural `validate` call; see
[known limits](../bugs/README.md#no-custom-schema-validator).

## Example

```mire
set user_schema = schema::object::schema()
set user_schema = schema::object::field(user_schema, "name", schema::type::schema("string"), true)
set user_schema = schema::object::field(user_schema, "age", schema::type::schema("int"), false)
set user_schema = schema::object::field(user_schema, "tags", schema::array::schema(schema::type::schema("string")), false)

set user = base::object() :i64 mut
set user = base::object::set(user, "name", base::string("Alice"))
set user = base::object::set(user, "age", base::int(30))
set user = base::object::set(user, "tags", base::array() :i64 mut)

set err = schema::validate(user_schema, user)
if err != 0 { use dasu(base::as::string(err)) }
```
