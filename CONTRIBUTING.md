# Contributing to opslet

Thank you for your interest in contributing to `opslet`.

## Ways to Contribute

- **Report bugs**: Open an issue in the relevant repository with reproduction steps, environment details, and logs.
- **Suggest features**: Open an issue describing the use case and expected behavior before starting large changes.
- **Improve documentation**: Fix typos, clarify guides, or add examples.
- **Submit pull requests**: Follow the workflow below.

## Pull Request Guidelines

1. Fork the target repository and create a branch from `main`.
2. Keep pull requests focused on a single topic and follow the existing code style.
3. Run the repository's build, typecheck, and test suite locally before submitting.
4. Update relevant documentation when changing user-facing behavior or protocol contracts.

## Commit Messages

Public repositories under `opslet` use English [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<scope>): <subject>
```

Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
Use a concise, lowercase imperative subject without a trailing period (for example, `fix(cli): handle empty payload in frame decoder`).

## Language

Code, comments, commit messages, issues, pull requests, and default documentation in public repositories are written in English.

## Security

Do not submit security vulnerabilities as public issues or pull requests. See `SECURITY.md` for private reporting instructions.

## Licensing

By contributing to a repository under the `opslet` organization, you agree that your contributions will be licensed under that repository's license (for example, `GPL-2.0-only` for `opslet` and `Apache-2.0` for SDKs and `web-console`).
