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

Run the checks that CI runs before you push:

```console
uv run --locked pytest
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked ty check
uv build
```

With `java` and `javac` on `PATH`, `pytest` also runs the interoperability
tests against the Java reference. CI runs them with Eclipse Temurin 8, 11, 17,
21 and 25, and the other tests on Python 3.10 through 3.14, free-threaded
3.14t, and the 3.15 previews.

## Code and tests

- The package has no runtime dependencies and supports Python 3.10+ on Linux,
  macOS and Windows; avoid platform-specific path or shell assumptions.
- `java.util.Properties`, as current OpenJDK implements its documented
  format, defines the expected behavior; the interoperability tests compare
  against it. Version-specific quirks are not reproduced.
- Public APIs have Google-style docstrings. Add a test for every observable
  behavior change, and reproducible measurements for a performance claim.

## Pull requests

A pull request does one thing, fills in the pull request template, and
includes tests, updated docstrings and README.md where the change shows, and
an entry under `## [Unreleased]` in CHANGELOG.md for anything a user would
notice. It is merged once CI passes and a maintainer approves it. By
contributing, you agree that your contribution is licensed under the project's
[MIT License](LICENSE).

## Releases

Maintainers release `X.Y.Z` versions. Before 1.0, the minor version rises for
new public behavior or intentional compatibility changes and the patch version
for fixes.

A release pull request updates `__version__` in
`src/dotproperties/__init__.py` and moves the changelog entries under
`## [X.Y.Z] - YYYY-MM-DD`. After it merges, tag the merge commit:

```console
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

The tag verifies the version and changelog, rebuilds and smoke-tests the
distribution, publishes to PyPI through Trusted Publishing, and creates a
GitHub release. Published PyPI files are immutable; correct a broken release
with a new version.
