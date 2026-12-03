# dotproperties

A zero-dependency, pure-Python reader and writer for the classic line-oriented
`java.util.Properties` format. Contributor workflow lives in
[CONTRIBUTING.md](CONTRIBUTING.md); this file adds what an agent needs on top.

## Layout

- `src/dotproperties/__init__.py`: public exports and `__version__`
- `src/dotproperties/_parser.py`: chunk, line, key/value, and escape parsing
- `src/dotproperties/_writer.py`: validation, ordering, and escaping
- `tests/`: format and stream behavior; `tests/interop/` holds the Java reference

## Scope

- The public API is `load`, `loads`, `dump`, and `dumps` over plain `dict`
  values, like `json` and `tomllib`. Do not add a `Properties` class or other
  stateful object.
- Out of scope until explicitly requested: XML, defaults chains, `getProperty`
  style accessors, interpolation, timestamp comments, and preserving comments
  or layout when editing a document.
- Runtime dependencies stay at zero.
- `str` input is decoded text (Java `Reader`); `bytes` input is ISO-8859-1
  (Java `InputStream`).

## Java compatibility

- Follow the documented format as current OpenJDK implements it. Interop tests
  run against Temurin 8 through 25.
- Do not reproduce version-specific or implementation quirks, such as the
  Java 8 `LineReader` treating a comment after an empty continuation as data,
  or OpenJDK dropping an empty continuation only when CRLF ends the document.

## Engineering rules

- Python 3.10 syntax and APIs; Linux, macOS, and Windows. Develop on 3.12.
- `load()` reads in bounded chunks. Test parser changes at chunk, line,
  key/value, and escape boundaries.
- Validate the whole mapping before writing so bad input cannot leave a
  partial document.
- Make the smallest coherent change and add the smallest test that protects
  the observable behavior. No tests that only restate constants or spelling.
- Back performance claims with measurements.
- Before finishing, check the diff for scope drift, stale docs, personal
  names or paths, and claims the checks did not cover.

## Reviews

- Stay read-only unless fixes are requested.
- Report a finding only with a precise location, a reproduction or governing
  rule, a concrete consequence, and the smallest credible fix. Skip style
  preferences, hypothetical risks, and unmeasured performance concerns.

## Verification

```console
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked ty check
uv build
```
