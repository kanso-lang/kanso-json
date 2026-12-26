# kanso-json

[![ci](https://github.com/ClayShentrup/kanso-json/actions/workflows/ci.yml/badge.svg)](https://github.com/ClayShentrup/kanso-json/actions/workflows/ci.yml)

A complete JSON decoder and encoder written in [kanso](https://kanso-lang.dev) — the first real library in the language.

```
decode "{\"a\": [1, 2.5, null]}"     // ["a": [1 2.5 json_null]]
encode ["a": true "b": [1 2]]        // {"a":true,"b":[1,2]}
```

- **decode** — full JSON grammar: objects (string-keyed maps), arrays (lists), strings with every escape including `\uXXXX`, ints and floats, `true`/`false`/`null`. Text that is not JSON answers a `parse_failure`, whose `position` is the 1-based byte the decoder stopped at and whose `reason` says why. The caller gives it an arm of its own.
- **encode** — canonical output: sorted object keys, compact separators, escaped strings. Encoding is dispatch: one `encode` overload per JSON-visible type.

Every step of the parser answers either a position and a value or a `parse_failure`, and each step hands a failure on with an arm of its own. Every design decision this library forced on the language is documented at https://kanso-lang.dev/decisions.html.

## running the tests

```
git clone https://github.com/ClayShentrup/kanso && cd kanso && cargo build --release && cd ..
git clone https://github.com/ClayShentrup/kanso-json
./kanso/target/release/kanso test kanso-json/json.kso
```

The tests cover decoding every value class, escapes, unicode, whitespace, error positions, trailing-garbage detection, canonical encoding, and roundtripping.

## releases

`VERSION` names the release. When a pull request that raises it merges, `.github/workflows/release.yml` tags that commit `vX.Y.Z`, and `kanso install` resolves the highest such tag.

## status

Tracks the kanso reference interpreter on main; a copy at `lib/json/json.kso` in the kanso repo runs in that project's CI as its integration suite. This repo becomes the canonical package when the kanso package manager ships.

MIT licensed.
