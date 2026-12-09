# country-state-picker

<!-- agent-rules:core (QualyHQ/standards templates/agent-machine-rules.md; edit there, sync with scripts/sync-agent-rules.mjs) -->
## Working on a developer machine

For every coding agent (Claude Code, Codex, Cursor and others). Several sessions share the
machine; keep CPU, memory and disk quiet. Topic docs named "standards `docs/agents/<x>.md`" are
read on demand: `gh api repos/QualyHQ/standards/contents/docs/agents/<x>.md -H 'Accept: application/vnd.github.raw'`.

- **Scratch work** goes in `.claude/worktrees/` or a temp folder (on macOS one ending in
  `.noindex`), never across the repos folder. Delete a clone or worktree once its work is pushed;
  keep at most two.
- **Tests:** on a shared developer machine, one worker, one suite at a time (Jest/Vitest
  `--maxWorkers=1`, Playwright `--workers=1`). In CI (`GITHUB_ACTIONS=true`) or a cloud session
  (`CLAUDE_CODE_REMOTE=true`), use what the runner has. `--forceExit` on Jest runs you script. A new or
  changed test passes repeated runs (Playwright `--repeat-each=5`, Vitest
  `--sequence.shuffle --repeat=3`, Jest `--randomize`): wait for state, not time; no real clocks,
  randomness or network. Never raise retries or timeouts.
- **Processes:** stop every background process you started and time-limit long waits. Never stop
  one you did not start; report it.
- **Typecheck and push:** `~/.qualy/typecheck` where installed, never `tsc`; heavy jobs via
  `~/.qualy/slot` if present. Push a branch once, no retry loops; on failure, find why.
- **Secrets:** never print a secret value (`.env`, Secret Manager, CI secrets, Cloud Build trigger
  substitutions, which hold plaintext GitHub tokens). Key names only. A workflow that reads a
  secret at run time gets its own narrow one (standards `docs/agents/runtime-secrets.md`).
- **Credentials:** never a personal token. `npm ci` fails with 401/403 on `@qualyhq` packages? Call
  the support-core MCP tool `dev_credential_issue` (`scope: npm:qualyhq:read`, a reason) and run the
  `usage` command it returns; it lasts 1 h (standards `docs/agents/credentials.md`).
- **Google Cloud reads** (Qualy projects, not NexPay): the support-core MCP tool `dev_gcloud` (needs
  the developer role; missing, ask your user), never a local `gcloud` login. Tell your user what you
  found in your own words; never paste its output. A refused command is asked for, never worked
  around (standards `docs/agents/google-cloud.md`).
- **Words users see:** sector-agnostic, no education terms (contact, supplier or partner, item,
  tenant); say "split", never "commission".
- **Copy:** before writing UI text, read standards `docs/agents/copy.md`.
- **No regressions:** we move money, so tests lock in current behaviour and a behaviour change
  must turn something red. Cover every path and money edge case, not the happy path; a bug fix
  ships with its test (standards `docs/agents/testing.md`).
- **ADRs:** a big feature, a money or auth change, or anything hard to reverse gets an ADR,
  `Proposed` before you build, accepted by the owner. It needs `## Module map` and `## Data shape`
  headings, each a ```mermaid block (never ASCII art) or `None: <reason>`; pre-push and CI refuse it
  otherwise (how: QualyHQ/standards `docs/agents/adr.md`).
- **Extend before you add a module:** extend the module that owns the entity or flow (sub-modules are
  fine). A new module, route prefix or entity only for a new responsibility in the ADR's Module map,
  with its `Reuse:` line (standards `docs/agents/modules.md`).
- **Lint and CI rules:** check what lint, the hooks and CI enforce before writing code, and never
  silence them (`eslint-disable`, `@ts-ignore`, skipped tests) to get green.
- **Qualy MCP** (product analytics, tickets, production data by impersonation): use it before
  guessing, read-only, and never copy real data out (standards `docs/agents/qualy-mcp.md`).
- **Instrumentation is part of the feature:** a new feature adds the events we will want to know
  about, in the same change (standards `docs/agents/analytics.md`).
- **MCP tools and apps are part of the feature:** a new feature or endpoint ships its MCP tools, or
  the PR's Details say why none (standards `docs/agents/mcp.md`). In dashboard, kit, mcp-apps and
  core, a change to a record screen, wording, action or tool output checks its apps (`mcp-apps.md`).
- **Docs are part of the feature:** a new feature or a material UI change updates the training
  guides in `QualyHQ/pws`; a new or changed API updates `QualyHQ/docs`. Each its own PR, linked
  both ways (standards `docs/agents/training.md`).

## Pull requests

- **Master** takes changes by PR only. Open PRs as drafts; CI runs when `gh pr ready <n>`.
- **Open the PR complete, in one command:** body from the template (`## Summary` filled, the
  `Project:` line below) and a risk label only when one applies. Checks run on open, so a later fix leaves a red run.
- **Before `gh pr ready`,** at the worker limit under Tests: lint, typecheck, the related tests, the whole suite when
  you changed shared code; and an independent review (Codex or Kimi via `peer`, else a fresh
  sub-agent). Detail: standards `docs/agents/pull-requests.md` and `docs/agents/reviews.md`.
- **After opening a PR:** watch it and fix it yourself until it merges, without being asked (desktop
  app: Auto-fix and CI monitor for the session's own repo; check other repos' CI yourself). Merge on `ci-gate`.
  Reproduce each failure locally, fix the cause, batch related fixes into one push. Never skip a
  test or bypass a gate; ask the owner after 3 failed attempts or when it needs a product decision.
- **Push in batches:** every push to a ready PR reruns its whole CI tier. Commit locally as often as
  you like; iterate in the draft and push each round's fixes (review, CI, follow-ups) at once, never
  to see what CI says. More coming? `gh pr ready --undo` until it's in.
- **Merged isn't done:** watch `master`'s run for your merge commit, promote, and report it live or
  say what stopped it. An "Advisory blocks the deploy" warning means it won't deploy yet.
- **Tickets, ideas and projects** (support-core ADR-062, ADR-064): before opening a PR, read the
  projects (Qualy MCP `project_list`; `project_items_for` on its ticket or idea) and tell the user
  which fit, best first. None fits and the work is project-sized: recommend a new one
  (`project_create` makes a suggestion; accept it with `project_accept` once your user agrees); small work is
  `Project: none`. The body carries `Project: PRJ-…` or `Milestone: MS-…` (the PR template check
  fails without one), plus `Fixes:`/`Ticket: TKT-…` and `Implements:`/`Idea: IDEA-…`; confirm
  ticket links with `ticket_link_add`. Merging never closes a ticket or emails a customer.
<!-- /agent-rules:core -->
