# AI Engineering Kit

A single, project-agnostic workflow for small teams using coding agents (Claude Code, Codex, Antigravity, DeepSeek-based agents, …).

- **Discovery** (`exploring-idea`, `shaping-feature`, `intaking-ticket`): Decides whether to
  build it, shapes how it should work, or turns a tracker's acceptance criteria into criteria
  somebody can actually check — then stops.
- **New project** (`shaping-project` + Spec Kit roadmap): Turns a BRD into an approved MVP roadmap, then runs the first slice through an existing lane.
- **Spec Kit**: Owns requirements, plans, and tasks. Once specified, it is the only source of truth.
- **Execution skills** (adapted from Superpowers): Own discipline: isolation, debugging, parallelism, verification, and review.
- **Humans**: Use BLOCKED, NEEDS DECISION, or DONE for handoffs; discovery and progress updates remain allowed.

```text
Change request ─► unclear how? ─► shaping-feature ─► Feature Brief ─┐
               └► unclear whether? ─► Spec Kit assess ──────────────┤
                                                                    ▼
                            classify lane (core/classification.md)
   SMALL  ─► execute ─► verify ─► review ─► DONE
   NORMAL ─► specify ─► plan ─► tasks ─► READY TO BUILD ─► execute ─► verify ─► review ─► DONE
   LARGE  ─► research ─► specify ─► clarify ─► plan ─► NEEDS DECISION ─► tasks ─► analyze
             ─► READY TO BUILD ─► worktree ─► execute ─► verify ─► independent review ─► DONE
```

## Layout

```text
ai-engineering-kit/
├─ KIT.md                repository overview for humans (not installed as a skill)
├─ core/                 canonical workflow and policies (installed to .aiek/core/)
│  ├─ WORKFLOW.md        the one workflow; stage owners; mandatory vs optional
│  ├─ classification.md  Small / Normal / Large rubric and hard triggers
│  ├─ handoffs.md        BLOCKED / NEEDS DECISION / DONE formats
│  ├─ parallelism.md     five independence rules
│  ├─ adapter-contract.md, command-discovery.md
│  └─ router.md          block inserted into the project's AGENTS.md
├─ skills/               Agent Skills (SKILL.md), harness-neutral
│  ├─ exploring-idea     should we build it? → Idea Note → drop / shape / assess / decide
│  ├─ shaping-feature    discovery → Feature Brief → stop
│  ├─ intaking-ticket    criteria from a tracker → checkable criteria + traceability → stop
│  ├─ shaping-project    BRD discovery → Project Brief → stop
│  ├─ executing-task     task loop over Spec Kit tasks.md (or a Small change)
│  ├─ shipping-infrastructure  infra/pipeline/deploy/capacity: ops evidence, not tests
│  ├─ verifying-change   mandatory evidence gate
│  ├─ reviewing-change   lane-appropriate review + receiving feedback
│  ├─ authoring-pr       PR description from evidence + author self-review
│  ├─ accepting-change   acceptance pass: scenario re-run, sign-off sheet, ops evidence
│  ├─ systematic-debugging, using-worktrees, parallel-development
│  └─ test-driven-development, finishing-branch   (optional)
├─ speckit/              Spec Kit extension (aiek), preset (aiek-core), workflows
├─ adapters/             default (auto-discovers commands), orchexa, and _template
├─ scripts/install.sh    installs into an existing project
├─ scripts/init-project.sh  creates an empty project from a BRD
└─ docs/                 local review UI, workflow guide, adapter guide, plans
```

The root [`KIT.md`](KIT.md) is a repository overview for humans, not a skill: the installer
copies the individual skills from `skills/`. Earlier versions shipped a root `SKILL.md`, which
was ambiguous because a kit whose unit of installation is the individual skill could also be
loaded as if it were one meta-skill. `KIT.md` has no frontmatter and is never installed.

## Install into a project

From npm (no checkout, no bash required):

```bash
cd /path/to/project
specify init --here --integration claude     # once; or codex, agy, copilot, ...
npx @moment/aiek install . --speckit
# options: --harness claude,codex,agy  --adapter <name|path>  --profile lite|core|discovery|full
#          --only <skills>  --skip <skills>  --prefix <p|none>
#          --link  --force  --dry-run
```

From a checkout (kit development, CI):

```bash
/path/to/ai-engineering-kit/scripts/install.sh . --speckit
```

Both installers produce the same tree; `tests/install.test.ts` asserts it byte for byte. The
Node CLI has no bash dependency, so it also works on Windows.

This installs:

- `.aiek/core/*.md`, `.aiek/adapter.md`, and `.aiek/NOTICE.md`
- The skills into `.claude/skills/` (Claude Code) and/or `.agents/skills/` (Codex, Antigravity)
- `.aiek/scripts/*.py`: optional helper scripts (`resolve_adapter`, `verify`, `worktree`,
  `traceability`) that skills use when present and that never replace the manual fallback
- A marked kit block in `AGENTS.md`, and a `CLAUDE.md` that imports it for Claude Code
- With `--speckit`: the `aiek` extension, the `aiek-core` preset, and the two workflows

For Small work, use `scripts/install.sh <project> --profile lite` or
`npx @moment/aiek install <project> --profile lite`. Lite installs 5 execution, debugging,
verification, review and PR skills; the canonical [Small inline path](core/small-changes.md)
avoids repeated stage loading. Required discovery, risky changes and release work still
need their own skills and planner. Installs are additive; lite does not prune an existing full
installation. Use a fresh target when measuring lite.

The default `--profile full` installs all 15 skills. Use `--profile core` for the 11
execution/verification/integration skills, or `--profile discovery` for the 4 discovery skills;
`--only` and `--skip` tune the selection. Adapter `references/` and `scripts/` are copied to
`.aiek/adapter/` when the adapter has them.

Skills are installed under the `aiek-` namespace by default (`aiek-executing-task`,
`aiek-verifying-change`, …), so a project or another kit can keep a bare `executing-task` without
the two colliding. The prefix is applied to the skill directory, the `SKILL.md` `name`, the
router text in `AGENTS.md` and every skill reference inside the installed copies. Pass
`--prefix none` for the bare names, or `--prefix <ns>` for a different namespace. Skills
installed before this default existed keep their bare names; delete those directories after
installing with a prefix. `--prefix` cannot be combined with `--link`.

Next steps:

- Fill in `.aiek/adapter.md` (see [docs/adding-an-adapter.md](docs/adding-an-adapter.md)).
- For "should we build this?" triage, also run `specify extension add assess`.

**Skill dependencies.** Skill frontmatter contains only the open Agent Skills fields `name` and
`description` — no extra dependency fields. Instead, the installed skills depend on the files the
installer writes: `.aiek/core/*.md` (the canonical workflow and policies) and `.aiek/adapter.md`
(this project's commands, paths, risk areas and conventions). Both are resolved at the installed
paths, not from the kit checkout. If `.aiek/` is missing, the skills have no rules or project
facts to follow: re-run `scripts/install.sh` for the project instead of working around it.

**Agent Skills ecosystem.** The tarball ships `skills/<name>/SKILL.md` at its root, so
`npm i -D @moment/aiek && npx skills experimental_sync` also discovers the skills for
[`npx skills`](https://github.com/vercel-labs/skills) users. That path installs bare names and
does not write `.aiek/`; use `npx @moment/aiek install` when you want the workflow files,
profiles, adapter and `aiek-` namespace.

**Do not install Superpowers alongside this kit** in the same active session, including globally enabled plugins/skills. Its bootstrap and brainstorming → writing-plans chain duplicate the responsibilities this kit gives to Spec Kit.

### Harnesses

| Harness | Skills | Instructions | Spec Kit commands |
|---|---|---|---|
| Claude Code | `.claude/skills/` | `CLAUDE.md` → `@AGENTS.md` | `/speckit-<cmd>` |
| Codex | `.agents/skills/` | `AGENTS.md` | `$speckit-<cmd>` |
| Antigravity | `.agents/skills/` | `AGENTS.md` | `/speckit-<cmd>` |
| Others (DeepSeek-based CLIs, etc.) | copy `skills/` to the agent's skills dir, or point it at `.aiek/` | `AGENTS.md` or equivalent | per `specify init --integration` |

The installer requires Bash and Python 3 (use a compatible shell on other platforms).
Skill loading, command invocation and subagents still depend on the harness. Codex repository
skill discovery follows the [official customization docs](https://learn.chatgpt.com/docs/customization/overview#skills).

`.agents/skills/` is the canonical installed skills root; `.claude/skills/` is an optional
mirror for Claude Code. Install both only when both harnesses are used: the checker verifies the
two trees stay in parity. Skills use only the open Agent Skills fields (`name`, `description`);
nothing is harness-specific except the install path.

### Optional OMP project policy

`omp/APPEND_SYSTEM.md` is an optional task-selection policy for Oh My Pi (OMP). It is a **checkout-only integration asset**, not part of the published package file list or the core kit. OMP 19.3.0 discovers project `.omp/APPEND_SYSTEM.md` automatically at session start while retaining its default system prompt and generated context. It is main-session-only; task subagents do not inherit this append file. The text is advisory, not a lifecycle hook or enforcement boundary. See the [policy source](omp/APPEND_SYSTEM.md), versioned [OMP config discovery](https://github.com/can1357/oh-my-pi/blob/v19.3.0/docs/config-usage.md) and [prompt customization](https://github.com/can1357/oh-my-pi/blob/v19.3.0/docs/system-prompt-customization.md).
These policy labels are **guidance only**, not OMP `--profile` names or saved routing presets:

- **fast**: bounded, low-risk work; only choose a fast model explicitly if the operator requests or authorizes it.
- **deep**: difficult or integration work; keep the proven capable route stable through the execution segment. Never silently downgrade or switch provider.
- **inspect**: targeted read-only independent evaluation when it adds value; do not edit or run implementation verification.

Because an installed `smart-router.ts` may change the model on each prompt, a **deep** task should first pin the session to its configured strong execution role with `/route <role>` (then check `/route` status); avoid model/role directives in the task prompt, which the extension handles before its pin. If the extension is loaded but deep must not be re-routed, `/route off` disables it for that session. These are runtime controls, not policy profile names; choose the role from effective config and leave fallback behavior unchanged.

Enable from the kit checkout in the target project, only after checking effective instructions and any existing project/global append file (merge deliberately; explicit `--append-system-prompt` takes precedence). This guarded example refuses to overwrite a project append file:

```sh
test ! -e .omp/APPEND_SYSTEM.md || { echo 'Existing project append: merge manually; not overwriting.' >&2; exit 1; }
mkdir -p .omp
cp /path/to/ai-engineering-kit/omp/APPEND_SYSTEM.md .omp/APPEND_SYSTEM.md
```

If the active user-profile append file exists, preserve and merge its content before enabling because project scope may shadow it. Restart OMP to load changes. To disable, remove only the policy text you added (restore any pre-existing content), then restart the session. OMP task subagents do not receive `APPEND_SYSTEM.md`; pass them only relevant constraints explicitly.

The user extension directory also contains `smart-router.ts` and `orca-prefill.ts`. OMP 19.3.0's tagged [extension-loading rules](https://github.com/can1357/oh-my-pi/blob/v19.3.0/docs/extension-loading.md) auto-discover `<active-agent-dir>/extensions` for a normal session; `omp config get extensions --json` was empty, but that setting does not negate auto-discovery. The file is in the default user agent directory, so it is eligible across project working directories using that agent dir—not proof it loaded in the current API session. `--no-extensions`, a different profile/agent dir, or `OMP_SMART_ROUTER=off` can prevent its routing effect. Its `input` handler calls `setModel` from prompt intent, may route on each prompt, honors `/route <role|off|auto>`, and processes prompt model directives before a role pin. Verify `/route` in the active TUI session rather than assuming an active route. `orca-prefill.ts` is not prompt-policy injection: on a UI session start it copies `ORCA_OMP_PREFILL` into the editor when `ORCA_PANE_KEY` is set, then deletes that variable; it does not submit the text or set system context.

OMP 19.3.0 documents `agent_end` as notification-only, while `session_stop` is an awaited main-session hook that can block or request up to eight continuations; it does not cover task/subagent sessions and waits for agent-owned background jobs to idle. No stop hook was added: this task-selection policy is advisory, not a new enforcement/continuation mechanism, and its safety guidance must not create automatic retries or alter completion. The optional project append is discoverable only for the session whose working directory is that project root (native project discovery does not walk ancestors); the user extension directory follows the active agent/profile scope independently.

#### Compatibility snapshot (2026-11-30)

| Harness / installed version | Project entry point and reusable assets | Automatic task-time integration | Lifecycle and verification status |
|---|---|---|---|
| OMP 19.3.0 | `.omp/APPEND_SYSTEM.md`, `.omp/AGENTS.md`, `.omp/skills/`, project config | Append policy loads at session start; overlays require explicit `--config`, not task-selected automatically. | Optional checkpoint/rewind off by default. Append does not reach task subagents. Local append discovery and fixture model/read probe passed. Versioned [config](https://github.com/can1357/oh-my-pi/blob/v19.3.0/docs/config-usage.md) · [prompt](https://github.com/can1357/oh-my-pi/blob/v19.3.0/docs/system-prompt-customization.md). |
| Codex CLI 0.172.0 | Root `AGENTS.md`; `.agents/skills/` | Project guidance loads automatically; skill choice remains agent-directed, not a deterministic task lifecycle gate. No runtime probe. [Official customization docs](https://learn.chatgpt.com/docs/customization/overview). |
| Claude Code 2.1.295 | `CLAUDE.md`; `.claude/skills/` | Native instructions/skills; hooks are a separate opt-in path. No hook added or runtime probe. [Official docs](https://docs.anthropic.com/en/docs/claude-code/overview). |
| Cursor 3.32.4 | `.cursor/rules/`; use `AGENTS.md` / `.agents/skills/` only where the installed build supports them | Rules are guidance; hooks/plugins are separate and version-sensitive. No runtime probe. [Rules](https://cursor.com/docs/context/rules) · [Hooks](https://cursor.com/docs/hooks). |
| Antigravity CLI 1.5.18 (`agy`) | Kit supports `AGENTS.md` and `.agents/skills/` installs; verify current CLI discovery before relying on them | `agy` is installed, but no scoped policy-load or lifecycle probe was run. No hook added. [Official hooks docs](https://antigravity.google/docs/hooks). |
| DeepSeek Harness 0.2.1-rc.3 (`dsh`) | Kit identifies `dsh headless` as its primary real eval harness; `AGENTS.md` / skills are harness-specific inputs | Installed; no runtime probe in this task. Do not equate an OMP append file with DSH configuration. [Kit harness evaluation notes](docs/eval-2026-10-23.md). |

Versions are observations, not minimum supported versions. Before using hooks, config overlays or automatic gates, consult documentation for the exact installed version and inspect effective project configuration. Keep the kit adapter/workflow as the authority; small fixes use its Small lane, not a blind all-check verifier run.

The kit verifier's evidence is advisory and fingerprinted, not a blanket pass: its [adapter contract](core/adapter-contract.md#verification-evidence) distinguishes a clean check result from `completion: verified`, which requires explicit required acceptance cases; incomplete, stale, changed-source/config, or mismatched-scope evidence cannot prove the current task. A read-only request should not invoke this verifier. The OMP policy cannot enforce tool-call retries or stop hooks, so mutating calls with uncertain side effects must remain operator-gated.

#### Observed bottleneck and routing limits

| Observation | Evidence | Decision |
|---|---|---|
| Structured code navigation/diagnostics are locally available. | OMP 19.3.0 CLI advertises native `lsp` and `debug`; isolated prompt/tool probe proved only basic `read`. | Policy recommends native LSP for symbol work and debug only for a relevant running process; no extra integration added. |
| 9router content compression can greatly shrink repetitive tool output but costs local transformation time and is not proof of token/billing savings. | Router worker's exact v0.5.123 RTK synthetic 1,201-line repeated log A/B: middle sentinel retained; off 66,023→66,023 bytes (~0.056 ms), on 66,023→189 bytes (~1.002 ms). These are inline transformer bytes/timing, no provider request. | Keep original outputs/artifacts for evidence; use compression selectively and do not stack with OMP pruning/compaction without checking completeness. |
| Gateway route/fallback runtime state could not be read. | Local 9router settings request returned 401. Source v0.5.123 shows smart Combo depends on `comboStrategy=smart` plus resolver; RTK needs both `rtkEnabled` and `tokenSaverEnabled`. Values were not independently confirmed. | Do not tune routing or claim the user's reported smart/RTK toggles are effective. User-reported configuration is distinct from verified runtime state. |
| Requested reasoning and transport semantics remain partly unknown. | Authorized `9router/cx/gpt-6-luna:high` probe accepted explicit `--thinking high` and a basic `read`; catalog has reasoning=true but thinking-effort support false / no range. JSON-mode event parse was inconclusive; no context-limit, vision, nested-fallback, native-vs-gateway comparison, or billed-usage probe. Local deterministic v0.5.123 stream tests covered empty/reasoning-only retryable, structured tool deltas as content, and Chat `content_filter` as non-retryable for Chat/Responses/Anthropic; not live Combo/Fallback. | Preserve strong route for difficult work; report requested vs observed separately. No automatic downgrade or mutation retries. Per-request router `x-9router-token-saver: off` is documented by source, but no verified OMP switch was found. |

## Guide

A narrative walkthrough of all 15 skills — what each is for, when to reach for it, where it
stops, and five end-to-end scenarios — is in
[docs/huong-dan-workflow.md](docs/huong-dan-workflow.md) (Vietnamese).

## Using it day to day

| You say | What happens |
|---|---|
| "Fix the typo in the signup email" | SMALL: execute → verify → self-review → DONE |
| "Users want to export reports somehow" | `shaping-feature` asks questions → Feature Brief → you run `specify` with it |
| "Add CSV export to the reports page" | NORMAL: specify → plan → tasks → READY TO BUILD → implement → verify/review hooks → DONE |
| "Move billing to usage-based pricing" | LARGE: research, spec, plan → NEEDS DECISION → tasks → analyze → worktree → implement → independent review → DONE |
| "Should we build offline mode?" | `exploring-idea` → Idea Note → drop, shape, or Spec Kit `assess` |
| "Here is ticket ABC-123 with its acceptance criteria" | `intaking-ticket` → checkable criteria + traceability, or BLOCKED with questions for the requester |
| "Move staging onto the new cluster" | INFRA: decision recorded → `shipping-infrastructure` → ops evidence → rehearsed rollback → `accepting-change` |
| "Open the PR for this" | `authoring-pr` → description built from the verification evidence, author self-review first |
| "Is this ready to release?" | `accepting-change` → scenario re-run + acceptance sheet + sign-off |

For supervised workflow runs (see [runner limits](speckit/README.md)):
`specify workflow run aiek-normal --input request="..."`

## Principles

- One workflow, one planner (Spec Kit, or the external planner named by `planning.mode`), and one
  source of truth for each artifact. One fact, one owner: link, never copy
  (`core/documentation.md`).
- Verification before DONE is mandatory. TDD is adapter-controlled. Where behavior cannot be
  tested, observed system state and measured thresholds carry the same burden of proof.
- Parallel only when five independence rules hold.
- Project specifics live in adapters and presets, never in skills.
- No ceremony for trivial changes.

## Validate the kit

Run `scripts/check.sh` (static contracts, skill metadata and `.claude`/`.agents` parity), then
`scripts/install.sh <existing-scratch-dir> --dry-run`. Run `python scripts/test.py` in an
environment with PyYAML for installer, profile and negative checks, and `python scripts/test_scripts.py`
for the helper scripts (standard library only). With a compatible `specify` on PATH, run
`python scripts/test-speckit.py` for real composition checks across the supported integrations.
These tests do not invoke coding agents.

The eval harness is harness-agnostic: `python3 scripts/eval_trigger.py --mock` and
`python3 scripts/eval_tasks.py --mock` run deterministic trigger/behavior checks offline
(the primary real harness is DeepSeek Harness, with Claude Code and Codex as optional smoke
harnesses). Results and limitations — including the per-scenario behaviour evidence and the preserved raw one-pass — are in
[docs/eval-2026-10-23.md](docs/eval-2026-10-23.md).

See [the workflow audit](docs/audit-2026-10-17.md) for fixes, evidence and remaining limits.

## Start a new project from a BRD

```bash
/path/to/ai-engineering-kit/scripts/init-project.sh /path/to/new-project \
  --brd /path/to/requirements.md --integration codex
cd /path/to/new-project
specify workflow run aiek-project --input brd="docs/inputs/requirements.md"
```

Use `claude`, `codex`, or `agy` for `--integration`. The target must be absent or empty; the
bootstrap refuses existing content and never overwrites it. It copies the BRD into
`docs/inputs/`, initializes Spec Kit and installs this kit. Check the copied BRD for sensitive
material before committing it. The default adapter discovers build commands once code exists;
fill in `.aiek/adapter.md` as the project takes shape.

The project workflow creates `docs/briefs/project-brief.md`, runs Spec Kit constitution,
creates `ROADMAP.md`, and pauses for explicit approval of the MVP. All project phases have
outcome goals; only MVP phases have detailed, independently testable slices. The first
approved slice enters the existing Small/Normal/Large path and the workflow stops after it.
Each later slice gets its own Spec Kit spec, plan, and tasks. Run the lane for later slices
one at a time after reconciling the roadmap.

The `aiek-project` runner is supervised. Its gate pauses for approval, but agent command
responses are not machine-enforced stage success. Inspect the Brief, constitution, roadmap,
first spec and DONE evidence rather than treating a successful runner exit as proof.

## Local Review UI

The optional Vietnamese review UI reads the documents in an installed project: requirements,
declared lane, decision sections, task checkboxes, source references, changes since your last
local review baseline, and a docs Copilot. It does not execute workflow tasks or certify gates.
The npm package is prepared for release but **has not been published by this change**; after
publication the intended command is `npx ai-engineering-kit web`.

Full setup, review flow, local data limits and the Copilot guide:
[docs/local-review-ui.md](docs/local-review-ui.md).

## Credits

Adapted from [obra/superpowers](https://github.com/obra/superpowers) (MIT) and built on [github/spec-kit](https://github.com/github/spec-kit) (MIT). See [NOTICE.md](NOTICE.md) and [docs/upstream-mapping.md](docs/upstream-mapping.md).
