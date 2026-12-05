[![Build Status](https://github.com/pqrs-org/cpp-gsl/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-gsl/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-gsl/blob/main/LICENSE.md)

# cpp-gsl

Utilities of `gsl`.

## Requirements

cpp-gsl depends the following classes.

- [GSL](https://github.com/microsoft/gsl)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
