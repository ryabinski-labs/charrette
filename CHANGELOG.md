# Changelog

Notable changes to this project. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) from 1.0.0
on. Before then, minor versions may break things.

## [Unreleased]

### Changed

- **New runs default to Gemini 4 instead of Gemini 3.8 Flash**, following
  [Google's model guide](https://aistudio.google.com/docs/choosing-a-model).
  `planner`, `spec` and `workerHeavy` move to `gemini-4-neon`. `reviewer` and
  `pm` move to `gemini-4-hydrogen`. `gemini-4-carbon` stays a manual choice.
  - **Existing runs are unaffected.** A recorded run keeps its models through
    every resume, including a run whose stored config leaves a role out.
    Resuming no longer moves a valid `reviewer` to the current default.
  - **To keep the old model,** name it in `charrette.config.json`, for example
    `"models": { "planner": "gemini-3.8-flash" }`. It is not retired and stays
    in the dashboard.
  - **Cost.** Per million tokens, Neon is $3/$15 against 3.8 Flash's standing
    $1.50/$7.50, so `planner`, `spec` and `workerHeavy` cost twice as much for
    the same tokens. Hydrogen is the same price as that standing rate. Google
    is charging $0.75/$3.75 for 3.8 Flash until 31 December 2026, so until then
    the bill for the same tokens is 4x on Neon and 2x on Hydrogen.
  - **Key.** Neon needs Google's paid API tier. On a free-tier key, point
    `planner`, `spec` and `workerHeavy` at `gemini-4-hydrogen`.
  - **Effort.** A level set on `gemini-3.8-flash` no longer reaches these roles
    by default. Set it on the Gemini 4 model instead.

### Added

- **Demo view in the dashboard.** Every file a pit stop's demo wrote can now be
  opened from the page, while the demo runs and afterwards. Browse by stop,
  filter, search and page through images, video, reports, JSON, CSV, logs and
  text. The open pit stop links to its evidence, and each file its report cites
  opens in the viewer. A running demo shows its last action, new files as they
  land, and a plain warning after ten quiet minutes.
- **Effort per model.** `"effort": { "gemini-4-neon": "high" }` in
  `charrette.config.json`, `--effort model=level` on `run` and `resume`, or the
  effort control beside each role in the dashboard. The setting belongs to the
  model, so it reaches every role on that model, and a session already running
  keeps its level. Each vendor gets its own parameter. A level the model does not
  take is refused when the config is read, with the valid levels named. Nothing
  is set by default, and a model with no setting is sent exactly what it was
  before. See [Effort per model](docs/OPERATIONS.md#effort-per-model).

### Security

- **All eleven open Dependabot alerts are closed**, plus the auto-dismissed
  `ws` advisory whose vulnerable copy was still installed and a third
  `cross-spawn` advisory `pnpm audit` had already picked up — thirteen
  advisories in all, and `pnpm audit` now reports none. Overrides lift `hono`
  to 4.13.16 (five advisories), `@hono/node-server` to 2.1.6 (three, including
  the second `serveStatic` path decode), `cross-spawn` to 7.1.2 (three,
  including the critical batch-file command injection), `qs` to 6.16.2 and
  `ws` to 8.23.1. The lockfile floor test names each new floor and advisory,
  and now covers the scoped-name parser the Hono adapter exercises.
- **Demo files are served masked and inert.** The new read-only routes use the
  dashboard's token and origin checks, stay inside the stop directory through
  symlinks, and mask credentials on the server for view, new tab and download
  alike. HTML and SVG are only ever sent as plain text. Pixels in screenshots
  cannot be masked.
- **The activity feed and pit stop reports are masked too.** Everything the event
  stream and `/api/state` send now goes through the same server-side masking, so
  a command with `AWS_SECRET_ACCESS_KEY=...` inline no longer reaches the page.
  The database still holds the original. The masking rules also lost two ways a
  long line could stall or crash the process driving the run.
- **Demo and live agents have a standing rule against real third-party systems.**
  No real API calls with real credentials, no minting or reading credentials
  (`gcloud` tokens, the Keychain), no changes to a real account. A step that needs
  one is reported as unverified.

### Fixed

- **A command that starts a background server no longer hangs for 30 minutes.**
  The Bash tool on non-Anthropic sessions waited for its output pipes to close,
  and a backgrounded server holds them open. It now returns when the shell exits,
  after a short drain, and the server keeps running.
- **Pit stop decisions reach every agent that judges the work.** Reviewers, the
  pit stop decider, the demo and live agents, QA, the advisor, the production
  validator and the validator's second pass now get them, marked as superseding
  the brief. Reviewers had been calling the operator's own decision scope drift.
- **A run keeps pushing after its pull request exists.** A merged CI fix used to
  stay local while the CI loop waited for it. The wait now also reads the checks
  of the commit it pushed rather than the one before.
- **A draft on the run's branch is taken over.** Whoever opened it, and however
  many times the run restarted, it gets the final description and is marked ready
  unless something on the record still holds it.
- **A refused `charrette resume` leaves the live run alone.** It used to start a
  dashboard and delete the live run's `dashboard.json` before exiting on the lock.
- **Pausing and resuming keeps the same dashboard URL,** as documented. The record
  was being deleted on the way out, so the token changed.
- **The process exits after a pause.** An open browser tab and the terminal's
  stdin each kept it alive, idle, until Ctrl-C.
- **The dashboard's model list offers Gemini 4 Carbon, Neon and Hydrogen, and
  no longer offers Haiku.** All three now have prices per million tokens:
  Carbon $4/$20 (its standing rate from 1 December 2026), Neon $3/$15, Hydrogen
  $1.50/$7.50. Without a price they were booked at the $10/$50 top-tier
  fallback, so a run on Hydrogen showed about six times its real cost. Haiku
  still works if a config names it for a role that allows it.
- **A blocked run can always get back to work.** Three closing-gate bugs
  together held run 614e06d5 BLOCKED with every pit-stop answer leading back
  to the same block:
  - A requirement the specification gave no scenario is now `unspecified`
    rather than `unclaimed`. Tasks claim requirements only through scenarios,
    so it could never be claimed and the gate could never open. It is still
    reported and still judged by the intent check.
  - Resuming a BLOCKED run opens the closing pit stop again, so the operator
    can redirect or re-plan. Before, the resume re-checked the gates, skipped
    the stop because one had already been shown, and blocked again.
  - The intent check now sees the operator's worded pit-stop decisions and
    judges the tree against them, not against the brief they replaced.

### Security

- **Agents no longer inherit every key charrette holds.** A session is built
  from a base allowlist of shell and toolchain variables, plus the Claude login
  a Claude session needs, instead of `{ ...process.env }`. The vendor keys, the
  GitHub token and cloud credentials are withheld from every agent that does
  not need them, so one prompt injection in a repository file or an install
  script cannot read them. A task that genuinely needs one gets it from
  `charrette.config.json`:

  ```json
  { "agentEnv": { "allow": ["STRIPE_TEST_KEY"] } }
  ```

  `run` and `resume` print `agent env   12 passed · +STRIPE_TEST_KEY · withheld
  GEMINI_API_KEY DEEPSEEK_API_KEY GITHUB_TOKEN` (names only, never values), and
  `run.agent_env` records the same names. An absent `agentEnv` block takes the
  allowlist, so old runs keep working; `{"agentEnv":{"inherit":true}}` restores
  the old whole-environment behaviour and says so in the banner. This is the
  breaking change in this release: a task whose key happened to be exported now
  fails until the key is allowed or inherit is set, and the banner names it.
- **Push notices on a headless host.** Set `CHARRETTE_NOTIFY_URL` (and
  optionally `CHARRETTE_NOTIFY_FORMAT`, `CHARRETTE_NOTIFY_TOKEN`) and charrette
  sends a notice to ntfy or any HTTPS endpoint when a gate opens, a task enters
  `NEEDS_HUMAN`, the run finishes or the run stops on an error. At most 20 per
  run per ten minutes, then one summary; a 5xx or a timeout is retried twice,
  and a failed notice is one `agent.log` line rather than a failed run.
  `charrette notify-test` sends one and prints the HTTP status.

### Changed

- **A run now publishes as it goes.** With the default `prMode: "single"`,
  charrette pushes `charrette/<runId>/main` after every task merges and keeps a
  draft rollup pull request open on it. The draft's description says the run
  is still in progress and must not be merged. When the run has been
  validated, charrette rewrites that same pull request with the final task list
  and verdicts and marks it ready, as before. Until then no gate counts the
  draft as the run's pull request. A run built ~97 commits over many hours
  while the operator's GitHub repository stayed empty, because nothing was
  pushed before the end. Pushes are coalesced, so a burst of merges costs one
  or two pushes, and the description is refreshed at most every five minutes.
  A failed push or a GitHub refusal is one `agent.log` line and never touches
  the merge. On a repository that does not allow draft pull requests, no
  progress PR is opened; the branch is still pushed. If someone closes the
  draft, charrette does not open another one. To keep the old behaviour, where
  nothing is pushed until the run has judged itself, set this in
  `charrette.config.json` (a resume applies it to a run in flight):

  ```json
  { "publish": "end" }
  ```

- **A missing base branch is created on origin.** If origin has no
  `baseBranch` (for example, a new GitHub repository with no commits), the run
  pushes the local one at start and on every `charrette resume`. Before, the
  run built everything and then could not open its pull request, because the
  base did not exist and charrette only pushes `charrette/<runId>/*`. The push
  is create-only (`--force-with-lease=refs/heads/<base>:`), so charrette never
  moves or overwrites a base branch that already exists. This is the one
  documented exception to SEC-5. If the push fails (no credentials, offline),
  the run says so and carries on.
- **Old models are retired.** Claude Fable 5 and 5.1, Opus 5, Sonnet 5,
  Haiku 4.5, and Gemini 3.6 and 3.7 Flash now run as their current
  replacement from the same vendor and tier: Fable 5.2, Opus 5.5, Sonnet 5.5,
  Haiku 5.5 and Gemini 3.8 Flash. That applies to `charrette.config.json`,
  `--model`, the dashboard and the models an existing run recorded when it
  started. A run created under the old defaults was still sending interface
  tasks to `claude-opus-5` after Opus 5.5 became the default; it now moves at
  its next `charrette resume`, which prints a `retired` line for each role that
  moved. The dashboard no longer offers retired models.

### Fixed

- **A product's own name no longer makes every task interface work.** The
  interface rule and the skill router matched the repository's name inside
  each task, so in a repository called `sales_dashboard` nearly every task,
  including the repo scaffold, went to `workerUi` on Opus with the design
  skills. Words from the repository's directory name are now ignored for that
  match. A task about the product's charts, pages or forms is still interface
  work.
- **`charrette resume` no longer re-routes a run to the model it is already
  on** when `charrette.config.json` still names a retired id.

## [0.3.0] - 2026-11-21

### Changed

- **New default models, across three vendors.** DeepSeek Flash now runs every
  role that builds or drives tools (`worker`, `workerLight`, `integrator`,
  `advisor`, `demo`, `live`, `repair`, `skillsmith`). Gemini 3.8 Flash runs the
  roles that read and decide (`planner`, `spec`, `pm`, `workerHeavy`). The
  Anthropic roles move to the current generation: `intake`, `prod` and
  `workerUi` to `claude-opus-5-5`, and `qa` to `claude-sonnet-5-5`. Runs
  already recorded keep the models they froze.
- **The pinned roles can be changed from the dashboard.** `intake`, `qa`,
  `prod` and `reviewer` were shown as locked text. Each now has a dropdown that
  offers only the models its pin allows, so a judge can move to a newer model
  from the same vendor but not to another vendor or that vendor's small tier.

### Added

- **A startup check for newer models.** `charrette run` and `charrette resume`
  list what each vendor in use serves and print a `newer` line for any role
  whose model has a newer release in the same family, with the flag and
  config line that would switch it. It recommends and never applies, stays
  within a family, and says when the newer model is not priced yet. A vendor
  that cannot be reached is skipped quietly. `CHARRETTE_MODEL_CHECK=0` turns
  it off.
- **Claude Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5** are priced
  ($8/$40, $4/$20, $2/$10 and $0.50/$2.50 per MTok) and offered in the
  dashboard. Haiku 5.5 is billed at its rate for prompts over 100K tokens,
  so the ledger can only over-charge it.

### Fixed

- **A non-Anthropic `repair` model could have invented a QA verdict.** Repair
  resumes the QA session to restate a verdict it did not format. Gemini,
  DeepSeek and OpenAI sessions cannot be resumed, so a repair on one of them
  started with nothing in front of it and was asked for "the conclusion you
  already reached". The re-ask now runs on `models.qa` whenever the repair
  model cannot resume.
- **A non-Anthropic planner lost the PRD after its first message.** When a
  plan took more than one message, a planner with no session to resume was
  asked for "the NEXT tasks" holding only the titles emitted so far. Each
  continuation now re-sends the briefing to a planner that cannot resume.
- **The output-ceiling warning no longer names the Agent SDK for a planner
  that does not run through it.**

## [0.2.0] - 2026-11-21

### Added

- **`spec-clarifier` is part of the run.** Intake carries it as its
  questioning method, and the spec agent writes the clarified PRD to
  `docs/prd/<feature>.md` with `spec_clarifier.py` (`validate --strict`)
  before deriving the `prd-to-tdd` artifact from it.
- **Routing for 13 more of the operator's skills**: `stripe-setup-specialist`,
  `accountant`, `app-store-publisher`, `play-store-publisher`,
  `lifecycle-email-engineer`, `legal-page-reviewer`, `technical-translator`,
  `sre`, `k8s-optimizer`, `cost-optimizer`, `sentinel` (security and auth),
  `human-writer` (docs, worker only), and `prod-validator` pinned to the
  `prod` role.
- **Sibling playbooks.** The indexer reads `aliases`, `tags` and
  `delegates_to`. Each carried skill's installed siblings are listed by path in
  the session's skills block, hash-checked like the skills themselves.

### Fixed

- **The security route named a skill that no longer exists.**
  `security-engineer` is now `sentinel`; the old name had been dropped without
  a word on every run.
- **A routed skill can answer to another name.** `skillRouting` now resolves a
  name through a skill's `aliases:` frontmatter when no skill has that exact
  name, so a DNS skill installed under its own name can still take the
  `dns-iac-engineer` route by listing it as an alias.
- **The acceptance gate could pass an unimplemented scenario.** `prd-to-tdd`
  stubs carry strict expected-failure markers, which a runner reports as ✓.
  The gate now runs the suite with `TDD_RED_CHECK=1`, which switches them off,
  and the spec agent scaffolds with `stubs --no-xfail` and proves the red bar
  with `lint-tests` and `verify-red`.
- **`roles` on a `skillRouting` rule in `charrette.config.json`** no longer
  makes the strict config schema reject the whole file.

### Changed

- **Regular build tasks now default to DeepSeek V4.1 Flash.** `models.worker`
  and `models.workerLight` are `deepseek-flash` at $0.30 input and $1.20 output
  per MTok at peak, roughly a tenth of Sonnet's input rate. `DEEPSEEK_API_KEY`
  is required for every run, and a run refuses to start without it. Interface
  tasks (`workerUi`, Opus 5) and the escalation ceiling (`workerHeavy`, Fable
  5.1) stay where they were. The DeepSeek client is OpenAI-compatible with two
  vendor differences the shared client now carries: `max_tokens` instead of
  `max_completion_tokens`, and the return of `reasoning_content` on every later
  tool turn. Runs already recorded keep the models they froze.

### Security

- **The operator's skills-discovery MCP is switched off inside run sessions.**
  Updated skills tell an agent to query it and read whatever `SKILL.md` it
  ranks, which bypassed routing and the injection-time hash check. Every
  session's skills block also says that a playbook's live-account steps
  (Stripe, app stores, DNS, monitors, email) are left to the operator.

- **All 23 dependency advisories reported by `pnpm audit` are closed** — 15 of
  them mirrored as open Dependabot alerts — including the critical
  `proxy-addr` IP-spoofing alert and the high `zod`, `body-parser`,
  `happy-dom`, `source-map-js`, `vite` and `nanoid` advisories. Overrides lift
  `fast-uri` to 3.1.9, `vite` to 7.3.7, `hono` to 4.13.14, `ip-address` to
  10.7.5, `source-map-js` to 1.2.2, `proxy-addr` to 2.0.8, `body-parser` to
  2.4.0 and `nanoid` to 3.3.18.

  `zod` moves to 4.6.7 across every package, the version the Agent SDK's own
  peer range asks for. Zod 4 applies a field's default even after `.partial()`,
  so config-file parsing now explicitly returns only the keys the file
  declared; without that, `init --force` would persist every default as if the
  operator had chosen it. A lockfile test fails the build if any security floor
  slips.

## [0.1.0] - 2026-09-18

First public release. `charrette` and the `@charrette/*` packages are on npm
from here; everything below happened before any of them was published, so it is
the starting state rather than a set of changes from something people were
running.

### Changed — BREAKING

- **The project is now called Charrette.** The working name "Harness" collided
  with Harness.io, a CI/CD company in the same goods class. See PRD §9 for the
  decision and the evidence behind it.

  What this renames:

  | Was | Now |
  |---|---|
  | `harness` (CLI) | `charrette` |
  | `@harness/*` (packages) | `@charrette/*` |
  | `HARNESS_*` (environment) | `CHARRETTE_*` |
  | `harness/<runId>/*` (branches) | `charrette/<runId>/*` |
  | `.harness/` (run state) | `.charrette/` |
  | `harness.config.json` | `charrette.config.json` |

  **Existing runs keep working.** A repository that has `.harness/` and no
  `.charrette/` is read exactly as before, legacy filenames included, and
  `harness.config.json` is still loaded when `charrette.config.json` is absent.
  Nothing migrates on its own — moving a live ledger is yours to decide, and
  both layouts stay readable until you do.

  **Environment variables do not have a fallback.** Rename `HARNESS_*` to
  `CHARRETTE_*` in your shell or `.env`. They were never read from a repository,
  so nothing on disk depends on them.

- **Minimum Node is now 22.13**, up from the previously documented 22.0.
  `node:sqlite` is only available without `--experimental-sqlite` from 22.13 and
  23.4 on, so the old floor did not actually work.

### Added

- **Releases publish from CI with no stored npm credential.**
  `.github/workflows/release.yml` runs on a `v*` tag and authenticates to npm
  through OIDC — a token minted for that one run and useless afterwards. It
  re-runs build and the full suite, refuses to publish if any package version
  disagrees with the tag, and attaches provenance so the npm page states which
  commit and which run produced the tarball. `docs/RELEASING.md` covers the
  registry-side setup, which lives on npmjs.com and is therefore invisible from
  the tree until it breaks.
- Publish metadata on every shipped package: `description`, `license`,
  `repository` (with `directory`), `homepage`, `bugs`, and
  `publishConfig.access: public` — without the last of those a scoped package's
  first publish is private by default.

- `LICENSE` (MIT), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `SUPPORT.md`, `MAINTAINERS.md`, `CODEOWNERS`, issue and pull request
  templates, Dependabot, and an OSS compliance check in CI.

### Changed

- Published tarballs no longer carry compiled tests. `files` is `dist` minus
  `dist/**/*.test.*`: the tests are still built, because `pnpm build` is what
  typechecks them, they simply are not part of what anyone installs. They were
  more than half the bytes — `@charrette/core` went from 1.4 MB to 716 KB.

- **The coverage gate is counts, not percentages, and two files sit above zero.**
  Vitest 4 made AST-aware remapping unconditional for the V8 provider, so a
  `.catch(() => fallback)` that never ran is no longer credited because the line
  it sits on did. Nothing regressed — the repository was never at 100% in the
  sense the number claimed — and all 54 statements, 52 functions, 27 branches
  and 14 lines of it are in `git.ts` and `runController.ts`, whose git and merge
  failure paths have never been exercised. The thresholds are now maximum
  uncovered *counts*, globally and per file, because a percentage floor absorbs
  new debt as a repository grows and a count does not: every other file is at
  zero, so an uncovered line anywhere else fails the build. Tracked in
  [#5](https://github.com/ryabinski-labs/charrette/issues/5); the numbers only
  move down.

- **`vitest.config.ts` is typechecked.** It belongs to no package, so
  `pnpm -r build` never saw it, and vitest loads it by stripping types rather
  than checking them — the one file that decides CI's exit code was the only
  unchecked TypeScript in the repository. `pnpm build` now runs
  `tsconfig.tools.json` over it.

### Security

- **No long-lived registry token exists for this project.** npm releases go
  through the OIDC trusted publisher above; the PyPI name reservations were
  placed with a token that was revoked immediately afterwards, and the
  revocation was confirmed by a rejected upload rather than by the tokens page.

- **`fast-uri` pinned to `^3.1.6`** (GHSA: host confusion via percent-encoded
  scheme normalization). It is a runtime dependency, reaching the project
  through both fastify's ajv compiler and the Agent SDK's ajv, neither of which
  has floated past the vulnerable 3.1.5 yet. The override goes away once they
  do.

- **`qs` lifted to `^6.16.0` and `hono` to `^4.13.5`** (GHSA-x5fp-wj9c-mxmx,
  GHSA-4mjr-xmp4-gh2g, GHSA-gqvv-2mrq-wpjv, GHSA-g6gw-c38x-mqfc,
  GHSA-crvj-82cr-hjcx). Both arrive through `@modelcontextprotocol/sdk` — express
  for its HTTP transport, `@hono/node-server` for its Hono one — and the SDK is
  driven over stdio here, so neither parser is on a path this project calls. They
  are installed, though, which is what an advisory scan sees, and nothing in the
  repository declares either package, so only a `pnpm-workspace.yaml` override
  could move the pin.

- **`vitest` upgraded to 4.1.11** (GHSA-82fw-gwwq-j7x9: arbitrary file read via
  `@vitest/mocker` redirect mocks). Reachable without authentication only
  through the standalone `mockerPlugin`/`interceptorPlugin` exports, which this
  project does not use — but there is no 3.x patch, so the fix is the major.
  Note for anyone with their own reporter: `onFinished` was **removed** from the
  reporter interface rather than deprecated, and an unrecognised key on a
  reporter object is silently never called.
- **Pull request CI no longer runs on self-hosted runners.** On a public
  repository that let any fork execute code on the project's own infrastructure.
  Pull requests now run on GitHub-hosted runners; `main` and manual dispatch
  still use self-hosted.
