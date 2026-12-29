# Contributing

## Workflow

1. Create a feature or fix branch from `main`.
2. Keep each pull request focused on a single change.
3. Run tests and verify that CI passes before requesting review.

## Repository hygiene

- Commit source code, configurations, and documentation only.
- Exclude raw or derived medical images, patient identifiers, `.env` files, credentials, model weights, virtual environments, and build caches.
- Keep file paths relative or parameterized through configuration rather than hardcoding local machine paths.
- Manage Python environments with `uv` and commit lockfiles where applicable.
