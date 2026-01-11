# AGENTS.md

This repository currently contains minimal project scaffolding. This file defines the default expectations for AI agents (and humans) making changes here.

## Goals

- Make small, reviewable changes.
- Prefer clear documentation over assumptions.
- Keep the repo easy to run/verify locally.

## Repository layout (current)

- `README.md`: Project name/notes (currently minimal).
- `AGENTS.md`: Agent operating guidelines (this file).

If/when code is added, keep a short “how to run/test/lint” section in `README.md` and update this file with the real commands.

## Working agreements

- **Don’t invent a tech stack**: If the repository doesn’t specify a language/tooling yet, avoid adding heavy frameworks unless the task requires it.
- **Be explicit about assumptions**: When something is unknown (e.g., build system), document what you inferred and why.
- **Prefer repo-native tooling**: If a formatter/linter/test runner exists, use it rather than introducing new ones.
- **Keep changes minimal**: Avoid drive-by refactors unless they directly support the requested change.

## Making changes

- **Search before editing**: Look for existing patterns, naming, and conventions before adding new ones.
- **Update docs with behavior**: If you add/rename scripts, commands, or files, update `README.md` accordingly.
- **Avoid breaking future automation**: Keep paths and file names stable; avoid OS-specific assumptions.

## Verification

Until the project defines tooling, verification is limited to:

- Ensure new/edited files are well-formed (e.g., valid Markdown).
- Ensure instructions are accurate for the current repository state.

When the repo gains implementation code, add the canonical commands here (and in `README.md`), for example:

- **Install**: `npm ci` / `pip install -r requirements.txt` / etc.
- **Format**: `prettier .` / `ruff format` / etc.
- **Lint**: `eslint .` / `ruff check` / etc.
- **Test**: `npm test` / `pytest` / etc.

## Git hygiene

- Keep commits focused (one logical change).
- Use descriptive messages explaining *why* the change is needed.
- Do not commit secrets (API keys, tokens, private URLs).

## Security & safety

- Treat any credentials, `.env` files, or tokens as sensitive—never add them to the repo.
- Prefer least-privilege defaults in any configuration you introduce.

