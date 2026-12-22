# Angular ESLint 10 Smoke Test

This package is a smoke test for using the Angular rules with ESLint 10. It installs ESLint 10 locally and lints the files in [tests/angular](../angular) which are linted with ESLint 9 by the [Angular smoke test](../angular/README.md). See [CONTRIBUTING.md](../../CONTRIBUTING.md#smoke-tests) for more information on smoke tests.

The Angular ESLint builder used by `ng lint` resolves the `eslint` installed at the repository root (ESLint 9), so this test runs the ESLint 10 CLI directly from the `tests/angular` directory.