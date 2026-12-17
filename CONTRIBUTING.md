# Contributing

These conventions apply to every FigureOut Labs repository unless the repository has its own CONTRIBUTING file.

## Workflow

1. Branch from `main` with a short descriptive name (`fix-invoice-totals`, `add-export`).
2. Keep each change focused, and write commit messages that say what changed and why.
3. Open a pull request using the template, and link the issue it closes.
4. Make sure tests and checks pass, and that UI changes include a screenshot or recording.
5. Merged branches are deleted automatically.

## Rules

- **Never commit secrets.** Keys, tokens, `.env` files and customer data stay out of git. Public repositories block pushes that contain known secret formats; private repositories have no such check, so review your diff before you push.
- Never commit client or personal data, even as test fixtures. Use made-up data.
- Dependencies are watched by Dependabot. Review and merge its security updates promptly.

## Reporting

Bugs and feature requests: open an issue using the templates. Security problems: follow [SECURITY.md](SECURITY.md) instead.
