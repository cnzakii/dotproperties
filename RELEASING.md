# Releasing

This applies only to maintainers preparing and publishing a release.

## Versions

Releases are `X.Y.Z` versions; the version is `__version__` in
`src/dotproperties/__init__.py`. Before 1.0, the minor version rises for new
public behavior or intentional compatibility changes and the patch version for
fixes.

## Prepare

A release pull request:

1. sets `__version__`;
2. moves the `## [Unreleased]` changelog entries under a
   `## [X.Y.Z] - YYYY-MM-DD` heading, with the UTC date, and keeps an empty
   `## [Unreleased]` section for later changes.

## Publish

After the pull request merges, tag the merge commit:

```console
git tag -a vX.Y.Z -m "vX.Y.Z"
git push origin vX.Y.Z
```

The **Release** workflow (`.github/workflows/release.yml`) checks that the tag
matches `__version__`, that CHANGELOG.md has a heading for that version, and
that the commit is on `main`. It reruns the lint, type, and non-interop test
checks, builds the sdist and rebuilds the wheel from it, smoke-tests the
installed wheel, publishes both to PyPI, and creates a GitHub release with
generated notes.

Publishing uses PyPI Trusted Publishing from the `release` environment, which
accepts only `v*` tags, so no token is stored; renaming the workflow file or
the environment breaks publishing until PyPI is updated. Published PyPI files
are immutable; correct a broken release with a new version.
