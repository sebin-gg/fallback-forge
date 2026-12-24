# AGENTS.md — Fallback Forge
Rules for agents and humans in this repo. Read before touch. Section numbers
stay fixed. Cite number in review ("breaks §2.3"), no paste text.

- **§1 Background**: where things are.
- **§2 Behaviour**: how to work.
- **§3 Output**: what to make.

## §1 Background
- **Project:** Vite/React dev tool. Makes light side route. Sends visitors
  there on bad network. Checks key actions with Playwright. See
  [README.md](README.md).
- **Package manager:** `pnpm` only (`pnpm install`, `pnpm run <script>`,
  `pnpm dlx`). Never commit `package-lock.json` or `yarn.lock`.
  - **`sfw` wrapper:** IF `sfw` on PATH, put it before package commands
  (`sfw pnpm install`). ELSE run bare command.
- **Runtime:** Node `>=22` (see `engines` in `package.json`). `inspect` and
  `verify` need Playwright Chromium
  (`pnpm exec playwright install chromium`).
- **Decisions:** live in `docs/adr/` (one file each, linked from
  `docs/adr/README.md`). This file points there. No copy.

### §1.1 Map
- `packages/fallback-forge/`: the tool (plain ESM, no build step). CLI in
  `bin/`, modules in `src/`, `node:test` specs in `test/`.
- `examples/event-site/`: demo target. Heavy on purpose. Vite/React, mock
  `/api/register`.
- `docs/adr/`: decision records.
- `.github/workflows/ci.yml`: lint, format, unit tests, build, e2e verify.

Logic live in pure, tested modules. CLI and plugin only wire. New logic =
new module plus spec, same change.

## §2 Behaviour
### §2.1 Architecture contract (no break, ever)
- **Work over looks.** Side route is semantic HTML, tiny CSS, little or no
  JavaScript. Never add framework, bundle, or web font to it.
- **Never drop key action in silence.** If `generate` cannot keep a declared
  action (bad endpoint, client-only logic), flag it in report. Quiet removal
  is bug.
- **Core is fixed, AI optional.** Every step works with no API key. AI only
  suggests outline (JSON). Our code always makes the HTML. Never let model
  put raw HTML in output.
- **Detection is best try.** Network signals differ per browser. Script never
  breaks full app when signals missing. Always give manual switch both ways.
- **Reuse, no fork.** Side route uses same routes and API endpoints. No
  second backend.
- **Simple code.** Small functions, clear names, one job per module, no
  guess-ahead abstractions. Agents: cyclomatic complexity ≤ 8 per function,
  best ≤ 5.
- **Security.** Never commit `.env`, API keys, tokens, approved QR codes, or
  participant data. AI keys come only from env vars (`OPENAI_API_KEY`,
  `OPENAI_BASE_URL`, `FALLBACK_FORGE_MODEL`). `.env.example` holds names,
  never values. Gitleaks runs as pre-commit hook.

### §2.2 Verify (before commit)
`pnpm verify` runs lint + format check + unit tests + build +
`git diff --check`. One by one:

```powershell
pnpm lint            # ESLint flat config, zero warnings
pnpm format:check    # Prettier (fix with pnpm format)
pnpm test            # node:test unit specs
pnpm build           # builds examples/event-site with the plugin
git diff --check     # no whitespace errors
pnpm demo:verify     # Playwright comparison run (slow; needs Chromium)
```

IF change is ≤3 files in one module THEN run its spec
(`node --test packages/fallback-forge/test/<name>.test.mjs`) and lint, ELSE
run `pnpm verify`. Run `pnpm demo:verify` when `inspect/`, `generate/`,
`detect/`, `verify/`, or sample site change. That is the product.

Touched `.github/workflows/`? Run `actionlint` local.

**Never make up results.** Log test output, deploy success, AI use, commit
times only if real. State what is verified. Mark rest planned or TODO. Say
what ran and what failed.

### §2.3 Git flow

- Small, clean, green commits. CI runs on every push.
- Half-done work gets honest `wip:` commit with state written down.
- No empty commits. No backdate. No force-push. No history rewrite.
- Before push: `git fetch origin`. If `main` moved, rebase on it.

### §2.4 Branches

- Delete merged branches, local and remote.
- Never delete `main`, branch with open PR, or branch whose content differs
  from `main`. Not sure? Ask.

### §2.5 Context (agents)

- Search (`rg`, glob). Read only what you need.
- No dump long output. Quote the key line.
- Write findings to disk. Cite `path:line` later.

### §2.6 Tool notes

- Git Bash breaks lone `/` argument into Windows path. Run slash-first args
  with `MSYS_NO_PATHCONV=1`.

## §3 Output

### §3.1 Commits
Conventional Commits only:
`feat|fix|perf|a11y|chore|docs|test|refactor|ci|build|style|revert|wip(scope):`
(see `commitlint.config.cjs`). Husky checks local. CI checks again on PRs.
Use `--no-verify` only when hooks truly broken, and say to user too.
Short, clear subject. Put "why" in body if not obvious.

### §3.2 Docs (same commit as change)

- **`CHANGELOG.md`** for each real change: true timestamp with timezone, what
  changed, why, files or feature hit, checks done, known limits. Newest first.
- **`README.md`** when setup, commands, env needs, behaviour, or demo steps
  change.
- **`AI_USAGE.md`** when agent helps in real way: task, help given, human
  review status, checks, fixes.
- **`docs/adr/`** IF change alters §2.1 contract, adds or removes a check, or
  overrules old decision. ELSE skip.
- **No big claims.** No "zero-config", "works everywhere", "fully tested"
  unless verified. Known limits go in README.
- Never commit built stuff: `dist/`, `node_modules/`, `.fallback-forge/`,
  `test-results/`, `playwright-report/`, `.env`, logs, scratch files.

### §3.3 Pull requests (if used)

Open against `main`. Fill `.github/pull_request_template.md`. Tick only what
you really ran. Title follows Conventional Commits.
