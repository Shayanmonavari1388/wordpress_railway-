# Contributing to WordPress on Railway

Thanks for your interest in improving WordPress on Railway.

## Getting started

1. Fork the repository and clone your fork.
2. Follow the download/install/run instructions in the [README](README.md).
3. Create a branch for your change.

## Making changes

- Keep changes focused; one topic per pull request.
- Match the existing code style and structure.
- Add or update tests when behavior changes.
- Update the README (Persian and English where both exist) when setup or behavior changes.
- Never commit passwords, tokens, API keys, or personal data.

## Checks

Run before opening a pull request:

```bash
docker build -t wordpress-railway:ci .
```

## Pull requests

Describe what changed, why, and how you tested it. Link any related issue.

## Reporting bugs and requesting features

Use the issue templates. For security problems, see [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

By contributing, you agree that your contribution is licensed under the project's MIT license.
