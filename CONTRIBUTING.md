# Contributing to dotproperties

Bug reports, fixes, tests, documentation, compatibility findings, performance
improvements and simplifications are welcome. Participation is governed by
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md); report vulnerabilities as
[SECURITY.md](SECURITY.md) describes, not in a public issue.

## Reporting a bug

Open an issue with:

- the versions of dotproperties, Python and the operating system, which this
  prints:

  ```console
  python -c "import dotproperties, platform, sys; print(dotproperties.__version__, sys.version, platform.platform())"
  ```

- the smallest `.properties` input or mapping that shows the problem, as a
  Python `str` or `bytes` literal so that whitespace, escapes and encoding
  survive, and the call you made;
- the result you expected, and what `java.util.Properties` produces if you
  checked;
- the complete traceback.

## Proposing a change

Open an issue before a pull request, for a fix as for a feature, so that the
problem and the approach are agreed before the code. A pull request without an
agreed issue may be closed.

## Development setup

Install Git and [uv](https://docs.astral.sh/uv/), then run:

```console
git clone https://github.com/cnzakii/dotproperties.git
cd dotproperties
uv sync --locked
```

The development interpreter is Python 3.12, pinned in `.python-version`. Run
the checks that CI runs before you push:

```console
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked ty check
uv build
```

With `java` and `javac` on `PATH`, `pytest` also runs the interoperability
tests (marker `interop`) against the Java reference; without them they skip.
CI runs them with Eclipse Temurin 8, 11, 17, 21 and 25, and the other tests on
Python 3.10 through 3.14, free-threaded 3.14t, and the 3.15 and 3.15t
previews on Linux, plus Python 3.12 on Windows and macOS.

## Design

- The public API is `load`, `loads`, `dump`, and `dumps` over plain `dict`
  values, like `json` and `tomllib`. There is no `Properties` class or other
  stateful object.
- Out of scope unless an agreed issue asks for them: XML, defaults chains,
  `getProperty` style accessors, interpolation, timestamp comments, and
  preserving comments or layout when editing a document.
- The package has no runtime dependencies and supports Python 3.10+ syntax and
  APIs on Linux, macOS and Windows; avoid platform-specific path or shell
  assumptions.
- `str` input is decoded text, like a Java `Reader`; `bytes` input is
  ISO-8859-1, like a Java `InputStream`.
- `load()` reads the stream in bounded chunks, never all at once.
- `dump()` and `dumps()` validate the whole mapping before writing, so bad
  input cannot leave a partial document.
- Public APIs have Google-style docstrings.

## Java compatibility

`java.util.Properties`, as current OpenJDK implements its documented format,
defines the expected behavior. The interoperability tests compare against
`tests/interop/JavaPropertiesReference.java` on Temurin 8 through 25.

Version-specific or implementation quirks are not reproduced: for example, the
Java 8 `LineReader` treating a comment after an empty continuation as data, or
OpenJDK dropping an empty continuation only when CRLF ends the document.

## Tests

- Add the smallest test that protects each observable behavior change. Do not
  add tests that only restate constants or spelling.
- Parser changes are tested at chunk, line, key/value, and escape boundaries.
- Tests that need Java carry the `interop` marker.

## Performance

Back a performance claim with reproducible measurements: the inputs, the
commands, and the before and after results, on the same machine and Python
version.

## Pull requests

A pull request does one thing, fills in the pull request template, and
includes tests, updated docstrings and README.md where the change shows, and
an entry under `## [Unreleased]` in CHANGELOG.md for anything a user would
notice, a line or two each. It is merged once CI passes and a maintainer
approves it.

Releases are described in [RELEASING.md](RELEASING.md).

## License

By contributing, you agree that your contribution is licensed under the
project's [MIT License](LICENSE).
