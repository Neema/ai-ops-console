# CLAUDE.md

Single-file prototype: `index.html` (vanilla JS, no dependencies, no build). Design: `docs/DESIGN.md`.

## Rules
- Keep it standalone: no external scripts, fonts or network requests.
- Every screen must render with empty data and with demo data.
- Demo data is fictional. Use `example.test` addresses and made-up names.
- Never commit personal data, credentials, local paths, private project names, or text from prompts and conversations. This covers code, comments, docs, dotfiles and commit messages.
- Comments and commit messages describe the code, not how or why it was requested.
- When a tenant has payload logging off, payloads must not be stored or shown on any screen.
