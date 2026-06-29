# Zero to Hero

An all-in-one Claude Code suite for taking a raw project repo to **production-ready**. It audits your repo against a production-readiness checklist and implements the gaps: automated releases, git/commit conventions, secrets hygiene, deployment config, CI/CD, and code-quality cleanup.

Framework-agnostic — works on any stack, with stack-specific recipes (starting with JS/React + Netlify + semantic-release).

## Install

### As a Claude Code plugin (recommended)

```
/plugin marketplace add james-worx/zero-to-hero
/plugin install zero-to-hero@zero-to-hero
```

Then run `/scrub-to-hero` (or just ask Claude to "get this repo from zero to hero").

### By cloning

```bash
git clone https://github.com/james-worx/zero-to-hero.git
```

Copy `plugins/zero-to-hero/skills/scrub-to-hero/` into your project's `.claude/skills/`,
or into `~/.claude/skills/` to make it available in every project.

## What it does

When invoked, the `scrub-to-hero` skill:

1. **Detects your stack** (Node, Python, Go, Rust… and the deploy target).
2. **Audits** the repo against the checklist and reports a done / missing / partial table.
3. **Confirms scope** with you — flagging anything with side effects.
4. **Implements** the chosen items, one concern per commit, with Conventional Commit messages.
5. **Verifies** the release/CI pipeline.

## The checklist

1. **Git hygiene** — branch naming + Conventional Commits
2. **Environment & secrets** — `.gitignore`, `.env.example`, local vs prod
3. **Deployment config** — committed, reproducible, backend consolidated
4. **Automated releases** — semantic-release (or equivalent) + changelog + GitHub Releases
5. **Continuous integration** — lint + test on PRs
6. **Code quality** — kill deprecated APIs, duplicated logic, hardcoded config, stale copy
7. **README** — a real one

Full details and copy-paste configs: [`CHECKLIST.md`](plugins/zero-to-hero/skills/scrub-to-hero/CHECKLIST.md).

## Repo layout

```
zero-to-hero/
├── .claude-plugin/marketplace.json     # marketplace manifest
└── plugins/zero-to-hero/
    ├── .claude-plugin/plugin.json      # plugin manifest
    └── skills/scrub-to-hero/
        ├── SKILL.md                    # the audit-and-fix process
        ├── CHECKLIST.md                # framework-agnostic reference
        └── references/
            └── node-netlify.md         # worked example (JS/React + Netlify)
```

## Contributing

Adding support for a new stack is just a new `references/<stack>.md` (e.g. `python-pypi.md`)
plus a line in the skill's file list. PRs welcome.

## License

MIT — see [LICENSE](LICENSE).
