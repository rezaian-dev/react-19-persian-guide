# Contributing

## Shared structure

- Preserve each project's domain content, public destinations, licenses and existing link restrictions.
- Keep source, tests, configuration and published/static assets in their established directories; do not mix generated output with hand-written source.
- Do not commit credentials, tokens, `.env` files, private source material or user data.
- For UI changes, check the Persian RTL and English LTR layouts, including 320px and desktop widths.

## Quality checks

- Use the package scripts already provided by the project.
- Run the available typecheck, build and test commands before committing.
- For static editions, verify local assets, navigation, PDF output and the published `docs/` directory.
- Keep changes focused; do not rewrite published history or rename branches as part of a cleanup.

## Commit convention

Use Conventional Commits with a short imperative summary:

```text
type(scope): concise summary
```

Use `feat` for new behavior, `fix` for corrections, `style` for presentation-only changes,
`docs` for documentation, `chore` for maintenance and `refactor` for behavior-preserving code changes.
New commits use lowercase text without emoji; existing history is left untouched.
