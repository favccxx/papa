# Repository Guidelines

始终使用简体中文回复

This repository contains documentation for the Tinper UI component libraries. It is not a source-code build repo; changes are Markdown-first.

## Project Structure & Module Organization

- `tinper-next/`: PC base (React 18) docs. Components live in `tinper-next/wui-<component>/` with `api.md`, optional `design.md`, and `demos/Demo*.md` (example: `tinper-next/wui-button/api.md`).
- `tinper-next-pro/`: PC pro docs. Components live in `tinper-next-pro/<ComponentName>/` with `readme.md` and `demos/`.
- `tinper-m/`: mobile base docs. Components live in `tinper-m/<component>/` with `README.md`, `API.md`, and `demos/`.
- `tinper-m-pro/`: mobile pro docs. Components live in `tinper-m-pro/<component>/` with `README.md`, `API.md`, and `demos/`.
- Root docs include `tinper-next-qa.md`, `tinper-next-qa-detail.md`, and quickstarts in `tinper-m/quickstart.md` and `tinper-m-pro/quickstart.md`.

## Build, Test, and Development Commands

- No build or test scripts are shipped in this repo (there is no `package.json` or Makefile).
- Use your editor's Markdown preview to verify formatting changes.
- To validate examples in a consumer app, install packages from the internal registry in a separate repo:

```bash
npm install ynpm-tool -g
ynpm install @tinper/next-ui --save
```

## Coding Style & Naming Conventions

- Match the casing used in the target module (`api.md` vs `API.md`, `readme.md` vs `README.md`).
- Demo files follow `Demo<number>.md` or `demo-<tag>-Demo<number>.md`; keep new demos in the same pattern.
- Prefer fenced code blocks with language tags (`tsx`, `bash`) and keep list indentation consistent (2 spaces for nested lists).

## Testing Guidelines

- There are no automated tests. Manually check for broken links, inconsistent headings, and mismatched API names.
- When changing a component API, update its `api.md` and any related demo in the same folder.

## Commit & Pull Request Guidelines

- Git history is not available in this checkout, so no commit convention can be inferred. Use your team's standard (for example, `docs(tinper-next): clarify Button props`).
- Keep PRs scoped to one component or doc family; include a short description, linked issue (if any), and a screenshot or preview link when rendering changes.

## Agent Notes

- See `CLAUDE.md` for repository scope, package names, and internal installation guidance.
