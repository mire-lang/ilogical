# Changelog

All notable changes to the ilogical library will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-21

### Added
- **`base::KIND_DATETIME` / `base::datetime` / `base::is::datetime` / `base::as::datetime`.** A TOML date/time value carried as its source string under a new kind tag, so callers that parse TOML can distinguish a date from a plain string.
- **`base::kind::name`.** Reports the name of a value kind (`null`, `bool`, `int`, `float`, `string`, `array`, `object`, `bytes`, `error`, `datetime`); `type::name` now delegates to it.
- **`base::array::concat`.** Concatenates two arrays into a new array without mutating the inputs.
- **`base::object::get_default`.** Reads a field, returning `default` when the key is absent or the value is not an object.
- **`base::object::merge`.** Merges `src` into `dst`, overwriting existing keys; a non-object `src` is ignored.
- **`format::json::decode::from::bytes`.** Decodes a JSON document from raw bytes and a length.
- **`format::bin::encode::to::hex`.** Hex dump of a binary value.
- **`format::toml::get`, `format::toml::set`, `format::toml::path`.** Read and write typed TOML values at a dotted path, and build a path array from a dotted key string.
- **`schema::int::range`, `schema::float::range`.** Integer and float range schemas.
- **`schema::validate::all`.** Collects every validation failure as a vector of strings instead of the first one only.

### Changed
- **The public names are hierarchical.** Every public function and struct of the package is spelled with `::` between the parts of its name, and no public name carries an underscore: `format::toml::decode` was `toml_decode`, `base::is::error` was `is_error`.
- **The manifest names the version it builds against.** The dependency carries `mire@2.1.5-beta`.
- **The status report is the version and the entry points.** `ilogical::status()` answers with the version and one entry point per namespace, with a one-line help for each.
- **The filesystem calls come from the platform layer.** The base module and the test harness reach `mire::pal` instead of the runtime's `pal_*` family.

## [0.1.1] - 2026-12-04

### Changed

- **The public names are hierarchical.** Every public function and struct of
  the package is now spelled with `::` between the parts of its name, and no
  public name carries an underscore: `format::toml::decode` was
  `toml_decode`, `base::is::error` was `is_error`, and the web entry points
  say which part of the request they answer. The rule is mechanical — each `_`
  of a name became `::` — so a name says which namespace it belongs to and a
  reader can find the rest of the family by the prefix. The declarations keep
  the `::`; the compiler normalizes a call to the dotted form it emits.
- **The status report is the version and the entry points.**
  `ilogical::status()` answers with the version and one entry point per
  namespace, with a one-line help for each.
- **The filesystem calls come from the platform layer.** The base module and
  the test harness reach `mire::pal` instead of the runtime's `pal_*` family,
  and the manifest names the libc surface the platform layer makes.
- **The runtime bindings are reached by their canonical path.** The base,
  format and buffer modules reached them by their short name, and the short
  name of a module follows the order the modules were loaded in. The platform
  layer has an umbrella module that asks for the same name, so a program that
  loaded `mire::pal` took the name first and the calls failed. The canonical
  path always names the module it spells, so that is what the package uses
  now.
- **The manifest names the version it builds against.** The dependency carries
  `mire@2.1.5-beta`, and the lockfile says which version of the standard
  library the package was resolved against.

## [0.1.0] - 2026-11-06

### Added

- **ilogical::base** — the dynamic `Value` type shared by every codec:
  - Constructors: `null()`, `bool()`, `int()`, `float()`, `string()`, `error()`, `array()`, `object()`, `blob()`
  - Kind constants and inspection: `K_*`, `kind()`, `is_*()`, `type_name()`
  - Accessors: `as_bool()`, `as_int()`, `as_float()`, `as_string()`, `as_bytes_ptr()`, `as_bytes_len()`
  - Arrays: `array_len()`, `array_get()`, `array_push()`
  - Objects: `object_len()`, `object_has()`, `object_get()`, `object_key_at()`, `object_value_at()`, `object_remove()`, `object_set()`
  - `clone()`, `equals()` and `to_string()`
- **ilogical::buffer** — growable byte buffer used by the encoders: `new()`, `len()`, `data()`, `reserve()`, `push_u8()`, `push_str()`, `push_i64()`, `push_f64()`, `to_str()`, `clear()`, `free()`.
- **ilogical::format** — JSON, TOML and binary codecs in pure Mire:
  - JSON: `json_decode()`, `json_encode()`, `json_encode_pretty()`
  - TOML: `toml_decode()`, `toml_encode()`
  - Binary (MessagePack-inspired): `bin_encode()`, `bin_encode_to_ptr()`, `bin_decode()`
  - Every decoder produces the same `base::Value`, so a document can be converted between formats without an intermediate string.
- **ilogical::schema** — structural schemas and validation:
  - `any()`, `type_schema()`, `object_schema()`, `array_schema()`, `union_schema()`
  - Field metadata: `object_field()`, `object_field_count()`, `object_field_required()`
  - `validate()` with recursive object, array and union checks
- **ilogical::encoding** — `base64_encode()`, `base64_decode()`, the URL-safe base64 variants, `hex_encode()`, `hex_decode()`, `percent_encode()`, `percent_decode()`.
- **ilogical::url** — `parse()`, `parse_with_base()`, `build()`, component setters and getters, `query_*()` helpers, `resolve()`, `resolve_str()` and `to_string()`.
- **ilogical::web** — HTTP message types and client configuration:
  - Methods and `method_name()` / `method_from_str()`
  - Headers: `headers_new()`, `headers_set()`, `headers_get()`, `headers_has()`, `headers_remove()`, `headers_count()`, `headers_key_at()`, `headers_value_at()`
  - Request and response builders
  - Client configuration: `client_new()`, `client_base_url()`, `client_timeout()`, `client_set_timeout()`, `client_set_default_header()`
  - Cookies: `cookie_new()`, `cookie_name()`, `cookie_value()`, `cookie_parse()`, `cookie_serialize()`, `cookie_jar_*()`

### Changed

- The library is pure Mire. The C JSON/TOML codecs were removed, the `[c]`
  section is gone, and the package depends only on `mire`.
- `ilogical` is the single owner of JSON and TOML in the ecosystem; Kioto no
  longer ships `modules/json` or `modules/toml`.

### Testing

- 154 per-symbol cases under `tests/<module>/symbols/*.mire`, covering success,
  limit and anomaly behaviour. Run them with:

  ```bash
  mire test tests --lib-dir "$PWD/.."
  ```

### Known limitations

- `web` provides message types and client configuration only. It has no
  transport; use `kioto::net` for sockets.
- Custom schema validators are not supported; schemas are structural.
- TOML documents are tables. `toml_encode()` on a non-object value emits an
  inline fragment, and `toml_decode()` rejects that fragment because it is not
  a document. Wrap the value in an object to round-trip it.
