# Zero to Hero: Production-Readiness Checklist

A repeatable, framework-agnostic workflow for turning a raw project repo into a production-ready, maintainable codebase. Each section is a phase — work top to bottom. Stack-specific commands and configs are in `references/`.

---

## 1. Git Hygiene

### Branch naming
Consistent `type/description` prefixes, kebab-case:

| Prefix | Use for |
|--------|---------|
| `feat/` | new features |
| `fix/` | bug fixes |
| `chore/` | maintenance, deps, config |
| `docs/` | documentation only |
| `refactor/` | code changes with no behavior change |

### Commit messages — Conventional Commits
Format: `type(scope): short description`. The type drives automated versioning:

- `fix:` → patch bump (1.0.0 → 1.0.1)
- `feat:` → minor bump (1.0.0 → 1.1.0)
- `feat!:` / `BREAKING CHANGE:` footer → major bump (1.0.0 → 2.0.0)
- `chore:` / `docs:` / `refactor:` → no release

Always explain the **why** in the body. The title says what changed; the body says why and what it unblocks.

---

## 2. Environment & Secrets

- **`.gitignore`** covers dependencies, `.env`, and build/output directories.
- **`.env.example`** — a committed template listing every required variable with placeholder values. Clone → copy → fill in.
- **Local vs production** — document how config differs (local URLs/keys vs platform-injected secrets). Never commit real secrets; inject them via the deploy platform's environment settings.

---

## 3. Deployment Configuration

- Commit the deploy config (`netlify.toml`, `vercel.json`, `Dockerfile`, etc.) so deploys are reproducible.
- **Consolidate the codebase.** Avoid git submodules for tightly-coupled backend code — they cause sync pain. If small enough, fold the backend into a serverless function in the same repo so one CI pipeline covers everything.
- Document which secrets must be set in the platform's environment.

---

## 4. Automated Releases

Use a release tool driven by Conventional Commits so versioning, changelogs, and GitHub Releases are automatic on every push to the release branch.

- Pick the tool for the stack (semantic-release for Node, python-semantic-release for Python, release-please for language-agnostic, etc.).
- Configure it to: analyze commits → bump version → update `CHANGELOG.md` → tag → publish a GitHub Release.
- Add a CI workflow that runs the release on pushes to the release branch.
- **CI must fetch full git history** — release tools read the whole log to compute the next version.
- Mark the release-bot commit with `[skip ci]` so it doesn't re-trigger the pipeline.

See `references/node-netlify.md` for a complete, copy-paste semantic-release + GitHub Actions setup.

---

## 5. Continuous Integration

- A workflow that lints + tests on every PR, before merge.
- A separate (or gated) release workflow on the default branch.
- Keep build/test commands in the workflow identical to what runs locally.

---

## 6. Code Quality (common patterns)

- **Deprecated APIs** — replace them (framework deprecations, EOL runtime features).
- **Remove duplicated logic** — if one layer handles a concern, don't replicate it in another. One source of truth, fewer round-trips.
- **Data out of code** — move static lists (models, feature flags, options) into data/config files.
- **Stale copy** — audit user-visible strings; remove references to products/features no longer used.

---

## 7. README

Replace the scaffold README with a project-specific one:

1. **What it is** — one paragraph.
2. **Local development** — exact clone/install/run commands.
3. **Environment variables** — link to `.env.example`, explain each.
4. **Deployment** — how to deploy, which secrets the platform needs.
5. **Architecture** — how the pieces fit together.

---

## Summary Checklist

- [ ] Branch naming follows `type/description`
- [ ] Commits follow Conventional Commits
- [ ] `.gitignore` covers deps, `.env`, build output
- [ ] `.env.example` lists all required variables
- [ ] Deploy config committed and reproducible
- [ ] Backend consolidated (no submodule)
- [ ] Release automation installed + configured
- [ ] Release CI workflow present (full history fetch)
- [ ] PR CI workflow lints + tests
- [ ] Deprecated APIs replaced
- [ ] Duplicate logic removed
- [ ] Static config moved out of code
- [ ] README updated (local dev + deployment)
- [ ] Stale/incorrect copy removed
