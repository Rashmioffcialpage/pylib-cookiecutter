# pylib-cookiecutter

Opinionated cookiecutter template for creating a new Python library —
pyproject.toml packaging, a src package skeleton, a pytest stub, and
GitHub Actions workflows for testing across Python 3.10-3.13 and
publishing to PyPI on release.

## Installation

```bash
pip install cookiecutter
```

## Usage

```bash
cookiecutter gh:Rashmioffcialpage/pylib-cookiecutter
```
```
lib_name []: my cool library
description []: Does something useful
hyphenated [my-cool-library]:
underscored [my_cool_library]:
github_username []: yourusername
author_name []: Your Name
```

Accept the suggested `hyphenated`/`underscored` defaults by hitting enter.
This creates a `my-cool-library/` directory with a working, installable
Python package.

## Bootstrapping a repo entirely through the GitHub web UI

This template is also used by
[pylib-template](https://github.com/Rashmioffcialpage/pylib-template), a
GitHub template repository that runs this cookiecutter automatically via
GitHub Actions the moment you create a new repo from it — no local
cookiecutter install needed. See that repo for details.

## Verified

`python-lib-cookiecutter` (my earlier project this template mirrors the
structure of) is Simon Willison's real, published cookiecutter template.
This repo reproduces its exact generated output shape, verified by
actually running `cookiecutter gh:Rashmioffcialpage/pylib-cookiecutter`
locally and confirming the generated package installs and its test suite
passes — see [pylib-template](https://github.com/Rashmioffcialpage/pylib-template)'s
README for the full real, end-to-end GitHub Actions verification (a repo
generated from the template, with CI actually running and passing).
