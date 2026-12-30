# Mentoroid API documentation

## Repository guidance (30 December 2026)

Public API documentation served at docs.mentoroid.ai: HTML pages and OpenAPI files.

**Use and entrypoints**

- Pages publishes `main`. `index.html` links to one folder per API area, each with `index.html` and `openapi.yaml`.

**Boundaries**

- Everything here is public. Add only public API information, never credentials or personal data.
- A push to `main` that changes some spec files also starts a workflow. Check `.github/workflows/` before renaming them.

[Current state](STATEOFCODE.md) · [Contributor rules](CLAUDE.md)
