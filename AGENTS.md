# dotproperties Agent Guide

This file is an entry point. [CONTRIBUTING.md](CONTRIBUTING.md) is the guide
for every change: read its Design, Java compatibility, Tests, and Pull
requests sections before editing, and its Performance section before
optimizing. [RELEASING.md](RELEASING.md) covers releases.

`dotproperties` is a zero-dependency, pure-Python reader and writer for the
classic line-oriented `java.util.Properties` format. `src/dotproperties`
holds the public exports and `__version__` (`__init__.py`), chunk, line,
key/value, and escape parsing (`_parser.py`), and validation, ordering, and
escaping (`_writer.py`). `tests/` covers format and stream behavior;
`tests/interop/JavaPropertiesReference.java` is the Java reference.

## Rules for agents

- Ask before adding public API or a dependency, changing format behavior, or
  making a substantial design change; bring what `java.util.Properties` does.
- Never loosen an assertion, delete a test, or change expected interop
  output to make a check pass.
- Iterate with `uv run --locked pytest -m "not interop"` (or one test file),
  run `uv run --locked pytest -m interop` when parsing or writing changes,
  then run every command in CONTRIBUTING.md's Development setup.

## Reviews

- Stay read-only unless fixes are requested.
- Report a finding only with a precise location, a reproduction or governing
  rule, a concrete consequence, and the smallest credible fix. Skip style
  preferences, hypothetical risks, and unmeasured performance concerns.
