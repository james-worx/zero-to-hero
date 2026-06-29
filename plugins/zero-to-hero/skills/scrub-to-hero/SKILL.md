---
name: scrub-to-hero
description: Take a raw, unpolished repo to production-ready. Use when the user wants to "productionize", "harden", "clean up", "scrub to hero", or get a project from "zero to hero" — setting up automated releases (semantic-release + CI), branch/commit conventions, environment/secrets hygiene, deployment config, dependency/backend consolidation, code-quality cleanup, and a real README. Framework-agnostic: walks the repo, reports what's missing against the checklist, and implements the pieces the user picks.
user-invocable: true
---

# Scrub to Hero

Turn a scrappy repo into a production-ready, maintainable one — for any stack. The reference checklist with copy-paste configs lives in `CHECKLIST.md` (same directory); stack-specific recipes live in `references/`. This skill is the *process* for applying them.

## Workflow

1. **Detect the stack.** Look at the repo to know which recipes apply: `package.json` (Node/JS), `pyproject.toml`/`requirements.txt` (Python), `go.mod` (Go), `Cargo.toml` (Rust), and the deploy target (`netlify.toml`, `vercel.json`, `Dockerfile`, `.github/workflows/`). This decides which `references/` file to lean on.

2. **Audit against the checklist.** Walk the repo and mark each item done / missing / partial:
   - **Git conventions** — recent branches follow `type/description`? Commits follow Conventional Commits? (`git log --oneline -20`, `git branch -a`)
   - **Secrets hygiene** — `.gitignore` covers deps/`.env`/build output? Is there a committed `.env.example`?
   - **Deployment** — deploy config present and committed? Backend a git submodule (smell) or consolidated?
   - **Automated releases** — release tooling installed (e.g. `semantic-release`)? Config present? CI workflow present?
   - **CI** — is there a workflow that lints/tests on PRs?
   - **Code quality** — deprecated APIs, duplicated logic across layers, hardcoded config that belongs in data files, stale UI/doc copy.
   - **README** — still the framework scaffold default, or project-specific?

3. **Report the gap.** Present a short table: each checklist item → done / missing / partial. Don't fix anything yet.

4. **Confirm scope.** Ask which items to implement (or "all"). Flag side-effecting items: release automation needs a CI token, consolidating a submodule backend is a larger refactor, branch protection changes repo settings.

5. **Implement, one concern per commit.** For each chosen item, make the change and commit with a Conventional Commit message that explains the *why* in the body. Keep commits scoped — one diff, one decision.
   - Branch first if on the default branch (use a `chore/` or `feat/` branch).
   - Commit/push only if the user asked; otherwise leave the tree ready and tell them.

6. **Verify the pipeline.** If release automation was set up, note that semantic-release needs full git history in CI (`fetch-depth: 0`) and runs only on the release branch. The first release is cut from commit history, so the commit hygiene from step 2 is what makes it work.

## Principles

- **One source of truth per concern.** If one layer already handles something, another layer shouldn't duplicate it.
- **Explain the why in commits.** The title says what changed; the body says why and what it unblocks.
- **Data out of code.** Static lists (models, flags, options) live in data/config files, not inline.
- **Audit before action.** Report the gap and let the user pick scope — don't silently rewrite the repo.

## Files

- `CHECKLIST.md` — the full 7-phase reference with copy-paste configs and a summary checklist.
- `references/node-netlify.md` — worked example for a JS/React + Netlify + semantic-release project.
- Add a `references/<stack>.md` when you build out a second stack (e.g. `python-pypi.md`).
