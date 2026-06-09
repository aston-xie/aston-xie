# AGENTS.md

Guidance for AI agents working in this repository.

## Repository overview

This is a **GitHub profile README** repository (`aston-xie/aston-xie`). The `README.md` in this repo is rendered on the GitHub user profile page. There is no application server, build pipeline, or test suite in this repo.

## Development workflow

1. Edit `README.md` (Markdown).
2. Preview locally (optional): render with Python `markdown` or lint with `npx markdownlint-cli README.md`.
3. Commit and push to `main` (or a feature branch) to update the live profile.

## Commands

| Task | Command | Notes |
|------|---------|-------|
| Lint README | `npx --yes markdownlint-cli README.md` | Style rules may flag GitHub's default template (e.g. `MD041` first-line heading). |
| Preview render | `python3 -c "import markdown, pathlib; print(markdown.markdown(pathlib.Path('README.md').read_text()))"` | Requires `pip install markdown` if not already available. |
| Test | — | No automated tests defined. |
| Build | — | No build step. |
| Dev server | — | No server; content is served by GitHub after push. |

## Cursor Cloud specific instructions

- **No services to start.** This repo has no `package.json`, Docker Compose, or backend/frontend apps. Do not look for `npm run dev` or similar.
- **Dependencies:** None are tracked in-repo. Optional tooling (`markdownlint-cli` via `npx`, Python `markdown` via `pip`) can be used ad hoc for validation; they are not required for every session.
- **Update script:** The VM update script is a no-op (`true`) because there are no project dependencies to refresh on startup.
- **Secrets:** No application secrets. Git push uses the environment's GitHub token on `origin`.
- **Profile update "hello world":** Edit `README.md`, run markdown lint/render if desired, then `git add`, `git commit`, and `git push origin main` to publish to the GitHub profile.
