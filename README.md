# `safe`

[![PkgGoDev](https://img.shields.io/badge/-reference-blue?logo=go&logoColor=white&labelColor=505050)](https://pkg.go.dev/github.com/thediveo/safe)
[![License](https://img.shields.io/github/license/thediveo/safe)](https://img.shields.io/github/license/thediveo/safe)
![build and test](https://github.com/thediveo/safe/actions/workflows/buildandtest.yaml/badge.svg?branch=master)
[![Go Report Card](https://goreportcard.com/badge/github.com/thediveo/safe)](https://goreportcard.com/report/github.com/thediveo/safe)
![Coverage](https://img.shields.io/badge/Coverage-100.0%25-brightgreen)

`safe` provides a concurrency-safe `safe.Buffer` io.Writer for use in unit
testing, without setting off Go's race detector.

## DevContainer

> [!CAUTION]
>
> Do **not** use VSCode's "~~Dev Containers: Clone Repository in Container
> Volume~~" command, as it is utterly broken by design, ignoring
> `.devcontainer/devcontainer.json`.

1. `git clone https://github.com/thediveo/safe`
2. in VSCode: Ctrl+Shift+P, "Dev Containers: Open Workspace in Container..."
3. select `safe.code-workspace` and off you go...

## Supported Go Versions

`safe` supports versions of Go that are noted by the [Go release
policy](https://golang.org/doc/devel/release.html#policy), that is, major
versions _N_ and _N_-1 (where _N_ is the current major version).

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md).

## Copyright and License

`safe` is Copyright 2024, 2026 Harald Albrecht, and licensed under the Apache
License, Version 2.0.
