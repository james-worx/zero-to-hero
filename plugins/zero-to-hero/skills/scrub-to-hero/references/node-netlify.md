# Reference: JS/React + Netlify + semantic-release

A complete worked example of the Zero-to-Hero checklist for a Create-React-App-style frontend with a Netlify serverless backend and automated releases. Copy-paste ready.

---

## Environment

`.gitignore`:
```
node_modules
.env
build/
```

`.env.example`:
```
# Local dev: point the frontend at a local API. Unset in prod (uses relative /api/*).
REACT_APP_API_URL=http://localhost:8888
GROQ_API_KEY=your_groq_api_key_here
MEM0_API_KEY=your_mem0_api_key_here
```

- **Local dev:** set `REACT_APP_API_URL` to your local server.
- **Production:** leave it unset; the frontend uses relative `/api/*` URLs.

---

## Deployment — Netlify

`netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = "build"
  functions = "netlify/functions"
```

Put the serverless function at `netlify/functions/api.mjs` and route all `/api/*` paths through it:
```js
export const config = {
  path: ["/api/chat", "/api/youtube-transcript"],
};
```

**Consolidate the backend** into this function instead of using a git submodule — one repo, one CI pipeline, no submodule sync pain.

---

## Automated Releases — semantic-release

Install:
```bash
npm install --save-dev semantic-release @semantic-release/changelog @semantic-release/git
```

`.releaserc.json`:
```json
{
  "branches": ["main"],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    ["@semantic-release/changelog", { "changelogFile": "CHANGELOG.md" }],
    ["@semantic-release/npm", { "npmPublish": false }],
    [
      "@semantic-release/git",
      {
        "assets": ["CHANGELOG.md", "package.json"],
        "message": "chore(release): ${nextRelease.version} [skip ci]\n\n${nextRelease.notes}"
      }
    ],
    "@semantic-release/github"
  ]
}
```

- `npmPublish: false` — bump `package.json` version without publishing to npm.
- `[skip ci]` — keep the bot's release commit from re-triggering CI.
- `@semantic-release/github` — creates a GitHub Release with the generated notes.

`.github/workflows/release.yml`:
```yaml
name: Release

on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      issues: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # required: semantic-release reads full history
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npx semantic-release
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## CI — lint & test on PRs

`.github/workflows/ci.yml`:
```yaml
name: CI

on:
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm test -- --watchAll=false
      - run: npm run build
```

---

## Code-quality fixes seen in CRA/React projects

- **Deprecated APIs** — replace `onKeyPress` with `onKeyDown`.
- **Remove duplicated logic** — if the backend already detects/handles something (e.g. YouTube URLs), don't replicate it in the frontend; one round-trip.
- **Data-driven config** — move static lists (model names, flags) into `src/data/*.json`.
- **Stale copy** — remove references to products no longer used (e.g. "powered by ChatGPT").
