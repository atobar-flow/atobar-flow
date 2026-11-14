# Product Requirements Document (PRD) — atobar-flow (Agentic Teams On BYOK And Repos)

`atobar-flow` (**ATOBAR** — **Agentic Teams On BYOK And Repos**) is a Hub-and-Spoke software factory built around GitHub. Co-founders and collaborators share their own LLM API keys (BYOK), plan work through GitHub Issues, and let isolated AI roles (`PLANNER`, `DEVELOPER`, `EVALUATOR`, `ARBITRATOR`) write, test, visually verify, and merge code across client repositories.

> **Status tags used in this document:**
> - `[AS-BUILT]` — Live on `main`.
> - `[VISION]` — Planned multi-collaborator, per-invoking-user BYOK (`J53`), verifiable price catalog, and multi-repo roadmap extensions.

---

## 1. Vision & BYOK Cost Routing

### 1.1 Why Atobar Exists
1. **Shared BYOK & Per-Repo, Per-Role Routing (`[AS-BUILT]` + `[VISION]`):** Co-founders and teams bring their own LLM API keys (BYOK) to build multi-repo products together. Today (`[AS-BUILT]`), teams share costs and route keys and models on a **per-repo, per-role** level (`tenant_llm_keys` + `tenant_role_llm`: e.g. assigning different providers and models to `planner`, `developer`, and `evaluator` per repository). More granular key management—such as **per-invoking-user** key routing and pooled co-founder budgets—is on the roadmap (`[VISION]`, tracked in [`docs/ROADMAP.md`](ROADMAP.md)).
2. **Per-Repo Knowledge Engine for Any BYOK Model (`[AS-BUILT]`):** Long-running coding agents typically waste dozens of tool turns rediscovering repository layout on cold VMs—or drift from house conventions when teams mix providers across roles. During onboarding and every N default-branch merges (`J50`), `flow_agent.knowledge` (`onboard_repo.py`) profiles the repository's directory topology, dependency manifests, and `AGENTS.md`/`CLAUDE.md` engineering rules into a schema- and Mermaid-validated `SotaWiki` (`repository_wikis`). At Phase 0 of every sandbox boot (`J38`), `flow-agent` injects that structured briefing into `PLANNER`, `DEVELOPER`, `EVALUATOR`, and `METRIC_COMPILER`—profiling **any** BYOK model supported by `nanobot` (`gemini`, `claude`, `deepseek`, `grok`, `openai`, or custom OpenAI-compatible endpoints via `tenant_role_llm`) into an immediate customer of that repository's in-house architecture and best practices without committing state files into the client repo.
3. **Fair Equity Split Among Collaborators:** Because AI writes the boilerplate, contributor value comes from two measurable inputs:
   - **Fiscal capital:** LLM tokens and AWS Spot compute paid by that contributor's keys.
   - **Architectural capital:** Jumbo Issues, metric specs, and PR course-corrections authored by that contributor that ship working features.
4. **GitHub Is the Only Workspace:** Humans coordinate with each other and with agents strictly through **Jumbo Issues** (planning) and **Pull Requests** (code, visual proof, and CI metric checks).
5. **Unattended Visual & Mobile QA:** Every PR is verified by an independent `EVALUATOR` on a separate Spot VM—capturing live X11/Playwright screenshots today (`[AS-BUILT]`) and booting headless **Android Studio / KVM emulators** for native mobile apps next (`[VISION]`).
6. **Zero Lock-In Lifecycle & Full Forkability:** Atobar is a thin, domain-neutral Hub-and-Spoke wrapper around GitHub. Client repos contain only `.github/workflows/flow-trigger.yml` and `flow-metrics.yml` (deleting those two files detaches the repo cleanly in one commit), and the factory monorepo itself is 100% open-source (MIT) and forkable for any workflow (web/mobile apps, internal tools, security patching, data pipelines, or documentation maintenance).

```mermaid
flowchart LR
  subgraph Personas["2 Target Personas (GitHub + BYOK)"]
    P1["P1: Co-Founder / Founding Architect (Iterative Specs, Minimal Surface & Contribution Split)"]
    P2["P2: Software Builder (Long-Running Agentic Jobs, PR Steering & Visual QA)"]
  end

  subgraph GitHub["Client Repositories (Zero Lock-In)"]
    ISS["Jumbo Issues (flow:plan / flow:feature)"]
    PR["Pull Requests (Screenshots + CI Metrics)"]
  end

  subgraph Atobar["Atobar Hub & Spot Swarm (Built-In Deterministic Ledger)"]
    HUB["Control Panel + Flow Engine + KMS Vault"]
    SWARM["Isolated Spot VMs: PLANNER -> DEVELOPER -> EVALUATOR -> ARBITRATOR"]
    LEDGER["[VISION] Proportional Fiscal + Architectural Contribution Ledger"]
  end

  P1 -->|"BYOK Keys, Jumbo Specs & Metric Gates"| HUB
  P1 -->|"Iterative Issues"| ISS
  P2 -->|"Long-Running Jobs & @atobar-flow-agent Steers"| PR
  P2 -->|"Two-Stage X11 / KVM QA Review"| PR
  ISS <-->|"Webhooks & Status"| HUB
  HUB <-->|"Dispatch & Telemetry"| SWARM
  SWARM -->|"Commits, Verdicts, Merges"| PR
  HUB -->|"Tracks Spend & Shipped Specs"| LEDGER
```

---

## 2. Target Personas & Anti-Goals

### 2.1 User Personas (`P1` & `P2`)

ATOBAR focuses on **two personas** and eliminates separate tool or accounting roles because GitHub is the only workspace and **ATOBAR itself is the deterministic ledger** (`loop_rounds`, `arbitration_decisions`, `tenant_goals`).

| ID | Persona | Role & Workflow | What They Need from Atobar (Incorporating Wrangler & QA Journeys) |
| :--- | :--- | :--- | :--- |
| **P1** | **Co-Founder / Founding Early Architect** | Builds iteratively on GitHub (`J1`, `J2`), minimizes operational/tool surfaces (`J6`), sets metric gates (`J5`), and proportionally calculates contributions with co-founders. | Zero-lock-in GitHub surface (only 2 workflow YAML files, no custom IDE, 1-commit exit), KMS `AES-GCM` BYOK key routing (per-repo/per-role `[AS-BUILT]`; per-invoking-user `[VISION]`), a Per-Repo Knowledge Engine (`SotaWiki` + `AGENTS.md` convention synthesis) so mixed-cost BYOK models adhere to house architecture, pure Python `arbitrate()` metric gates, and an automatic ledger attributing **Fiscal Share** (BYOK compute spend) and **Architectural Yield** (shipped Jumbo Issues & PR specs). |
| **P2** | **Software Builder (Long-Running Agentic Jobs)** | Dispatches, steers, and verifies long-running autonomous coding and QA jobs (`J3`, `J4`, `J5`) across web, backend, and mobile repos. | Phase-0 `SotaWiki` context injection on `nanobot` eliminating cold-boot file archaeology (`_ROLE_MAX_TOOL_ITERATIONS["planner"] = 8`), warm EC2 Spot VM `git worktree` handovers across `PLANNER -> DEVELOPER` and rework rounds (`J38`), live pinned-comment telemetry, plain-English `@atobar-flow-agent` PR steering (`J49`), and hard-isolated `EVALUATOR` runs on fresh Spot VMs (`WARM_HANDOVER_FORBIDDEN_ROLES`, `contents: read` token) with Stage 1 `file:#L` citations and Stage 2 live X11 window/process screenshot proof (`[AS-BUILT]`) or headless Android KVM emulators (`[VISION]`). |

### 2.2 Explicit Anti-Goals
- **No custom IDE or chat app:** All human planning and code review happen in GitHub Issues and PRs.
- **No Atobar SDK inside client repos:** Client repos never import `atobar-flow` packages at runtime.
- **No LLM in merge or budget decisions:** State transitions, circuit breakers, and metric pass/fail checks are 100% deterministic Python.

---

## 3. End-to-End User Journeys (`J1`–`J6`)

### J1 — Repo Onboarding & Pooled BYOK Staking (~5 Minutes)
| Step | Status | Action |
| :--- | :--- | :--- |
| **J1.1** | `[AS-BUILT]` | Co-founder signs into Control Panel via GitHub OAuth, installs the `atobar-flow-agent` GitHub App on the client repo, and runs `curl -fsSL .../onboard.sh \| bash`. |
| **J1.2** | `[AS-BUILT]` | Co-founder saves BYOK keys (`gemini`, `claude`, `openai`, `deepseek`, `grok`) encrypted with AWS KMS (`AES-GCM`) and routes models on a per-repo, per-role level (`tenant_role_llm`). |
| **J1.3** | `[VISION]` | Collaborators attach per-invoking-user or pooled co-founder provider keys with optional spend caps (`contributor_github_login`, `monthly_cap_usd`). |
| **J1.4** | `[AS-BUILT]` | The `onboarder` Spot role scans `README.md`, `AGENTS.md`/`CLAUDE.md`, directory structure, and manifests (`onboard_repo.py`) to publish the initial `SotaWiki` Knowledge Engine snapshot (including a validated Mermaid architecture diagram, `J50`) and opens the PR adding `.github/workflows/flow-trigger.yml` and `flow-metrics.yml`. |

### J2 — Jumbo Issue Planning & Spec-Sufficiency Gate
| Step | Status | Action |
| :--- | :--- | :--- |
| **J2.1** | `[AS-BUILT]` | Co-founder configures repository Target Metrics, Guardrails, and Goal Budgets (`tenant_goals`) and opens a GitHub Issue. |
| **J2.2** | `[AS-BUILT]` | When labeled `flow:feature` / `flow:plan` (or mentioned via `@atobar-flow-agent`), the deterministic Spec-Sufficiency Gate (`J38`) checks if the issue has concrete file targets and acceptance criteria. Well-specified issues go straight to `DEVELOPER`; broad issues go to `PLANNER`, which posts a `flow-plan` Task Ledger and pauses at `flow:needs-approval`. |
| **J2.3** | `[VISION]` | A Venture-level Jumbo Issue links child spoke issues across `api`, `web`, and `mobile` client repos (`venture_jumbo_links`). |

### J3 — Long-Running Execution, Warm Handover & PR Steering
| Step | Status | Action |
| :--- | :--- | :--- |
| **J3.1** | `[AS-BUILT]` | On approval (`flow:approved` or `@atobar-flow-agent approve`), `CONDUCTOR` launches an EC2 Spot VM. `PLANNER -> DEVELOPER` and rework turns reuse the warm Spot VM in isolated `git worktree` directories via `POST /v1/runs/{run_id}/turn-complete` (`J38`). |
| **J3.2** | `[AS-BUILT]` | Verifying roles (`EVALUATOR`, `ARBITRATOR`) never accept a warm handover from `DEVELOPER` (`WARM_HANDOVER_FORBIDDEN_ROLES`, `J43`); `EVALUATOR` always runs on a fresh Spot VM. |
| **J3.3** | `[AS-BUILT]` | Live tool calls, heartbeats, and USD spend stream into the pinned GitHub telemetry comment. Co-founders steer active or escalated PRs using `@atobar-flow-agent` comments (`J49`). |

### J4 — Unattended Visual & Mobile QA
| Step | Status | Action |
| :--- | :--- | :--- |
| **J4.1** | `[AS-BUILT]` | `EVALUATOR` checks out exact `head_sha`, waits for external GitHub Actions CI, and runs Stage 1 static/contract checks (`file:<path>#L<start>-L<end>`, `J39`). |
| **J4.2** | `[AS-BUILT]` | In Stage 2, `EVALUATOR` starts the app inside X11, records active windows (`xwininfo`) and OS processes (`ps`), uploads encrypted screenshots tagged with `data_mode` (`live` \| `synthetic` \| `hybrid`) (`J49`), and posts `flow-verdict` + `flow/eval`. |
| **J4.3** | `[VISION]` | When a repo sets `machine_image_profile: android-studio-kvm-x86`, `flow-engine` boots a KVM Spot AMI with headless Android Emulator + ADB so `EVALUATOR` captures native mobile screenshots. |

### J5 — Deterministic Metric Gate, Cost Settlement & Auto-Merge
| Step | Status | Action |
| :--- | :--- | :--- |
| **J5.1** | `[AS-BUILT]` | Once CI is green, `flow-verdict` is `approved`, and `flow-ack` has no open disputes on `head_sha`, `ARBITRATOR` verifies `flow-metrics.json` provenance from GitHub Actions and runs `arbitrate()` (zero LLM). |
| **J5.2** | `[AS-BUILT]` | Based on `arbitration.mode` (`shadow` -> `recommend` -> `auto_merge`), the PR is recorded, recommended, or squash-merged, and `repository_wikis` queues a coalesced Mermaid `SotaWiki` refresh after N merges (`J50`). |
| **J5.3** | `[AS-BUILT + VISION]` | `flow-engine` records turn spend in `loop_rounds.cost_usd` and `tenant_goals.spent_usd` (`[AS-BUILT]`), settles LLM + EC2 Spot compute against pinned price snapshots (`[VISION]`), and credits the co-founder fiscal/architectural ledger (`[VISION]`). |

### J6 — Goal Completion, Harvest & Zero-Lock-In Sunset
| Step | Status | Action |
| :--- | :--- | :--- |
| **J6.1** | `[AS-BUILT]` | After each merge, `goal_step()` re-evaluates default-branch metrics. When all target metrics pass, the goal moves to `met` and guardrails prevent regressions on future PRs. |
| **J6.2** | `[AS-BUILT + VISION]` | Co-founders export the final Contribution Ledger (`[VISION]`) and sunset or hand off any client repo by deleting `.github/workflows/flow-trigger.yml` and `flow-metrics.yml` (`[AS-BUILT]`). |

---

## 4. Functional & Non-Functional Requirements

### 4.1 Functional Requirements (`FR-1`..`FR-7`)

| ID | Requirement | Status | Summary |
| :--- | :--- | :--- | :--- |
| **FR-1** | **Bare-Bones GitHub Hub & Spoke Ingress** | `[AS-BUILT]` | Client repos hold only `flow-trigger.yml` and `flow-metrics.yml`. All webhooks and OIDC/Bearer events enter via `POST /v1/events` and `POST /v1/metrics`. |
| **FR-2** | **4-Role Loop & Warm Developer Handover** | `[AS-BUILT]` | `PLANNER`, `DEVELOPER`, `EVALUATOR`, and `ARBITRATOR` coordinate through GitHub comments. `DEVELOPER` can reuse a warm Spot VM across turns (`J38`); `EVALUATOR` always runs on a fresh Spot VM (`J43`). |
| **FR-3** | **Deterministic Conductor & Circuit Breakers** | `[AS-BUILT]` | Pure `step()` state machine (`contracts/src/atobar_contracts/machine.py`) enforces `max_review_rounds`, `max_repeat_finding`, `max_pr_cost_usd`, `max_pr_wall_clock_minutes`, and `tenant_goals` budgets without calling an LLM. |
| **FR-4** | **Unattended Visual QA & Spot Image Profiles** | `[AS-BUILT]` Web X11 / `[VISION]` Mobile KVM | Stage 1 static `file:#L` check + Stage 2 X11 screenshot capture with `xwininfo`/`ps` proof (`J39`, `J49`). `[VISION]` adds per-repo `machine_image_profile` (`web-x11-arm64`, `android-studio-kvm-x86`, `fullstack-compose`). |
| **FR-5** | **KMS BYOK Vault, Per-Repo/Per-Role Routing, Superuser EC2 Gate & Granular Key Management** | `[AS-BUILT]` Per-Repo/Per-Role BYOK + Turn Cost / `[VISION]` Per-Invoking-User, Superuser EC2 Gate, Price Catalog & Equity Ledger | KMS `AES-GCM` keys with `(tenant_id, provider)` AAD, per-repo and per-role model routing (`tenant_role_llm`), single-use `/llm-key` delivery, and per-turn cost in `loop_rounds` (`[AS-BUILT]`); per-invoking-user key billing, profile default keys, and Superuser EC2 provisioning gate (`platform_users.ec2_enabled` default `false` + dim-grey top ribbon + `/admin/users` panel in `J53`), janitor price snapshots + Spot cost, and co-founder Fiscal + Architectural equity attribution (`[VISION]`). |
| **FR-6** | **Per-Repo Knowledge Engine & Living Architecture Wiki (`SotaWiki`)** | `[AS-BUILT]` | `onboarder` scans repo topology, dependency manifests, and `AGENTS.md`/`CLAUDE.md` conventions (`onboard_repo.py`) into a schema- and Mermaid-validated `SotaWiki` (`validate_mermaid_diagram`), auto-refreshes it via a 1-bit coalescing queue after N default-branch merges (`J50`), and injects it at Phase 0 (`GET /v1/runs/{run_id}/wiki`) so any BYOK model running on `NanobotRuntime` follows per-repo best practices from Turn 1. |
| **FR-7** | **Multi-Repo Venture Grouping** | `[VISION]` | Group multiple microservice `tenants` under one `venture_id` and track cross-repo Jumbo Issue dependencies (`venture_jumbo_links`). |

### 4.2 Non-Functional Requirements (`NFR-1`..`NFR-4`)

| ID | Requirement | Status | Rule |
| :--- | :--- | :--- | :--- |
| **NFR-1** | **Zero-Trust Sandbox Isolation** | `[AS-BUILT]` | Spot VMs hold zero database keys, authenticate via single-run `FLOW_RUN_CREDENTIAL` + `X-Instance-ID`, receive role-scoped GitHub tokens (`contents: read` for `EVALUATOR`), and wrap all GitHub text in `<untrusted_content>` delimiters (`J42`–`J44`). |
| **NFR-2** | **Single-Writer Table Ownership** | `[AS-BUILT]` | `control-panel` writes only `CP_OWNED_TABLES`; `flow-engine` writes only `FE_OWNED_TABLES` and `FE_OWNED_RPCS` (enforced by `tests/test_table_ownership.py`). |
| **NFR-3** | **Deterministic Control & Arbitration** | `[AS-BUILT]` | `atobar_contracts` and `flow_engine` never import LLM SDKs (enforced by `tests/test_boundaries.py`). |
| **NFR-4** | **1-Commit Client Repo Exit** | `[AS-BUILT]` | Deleting `.github/workflows/flow-trigger.yml` and `flow-metrics.yml` completely disconnects a client repo with zero broken imports or runtime dependencies. |

---

## 5. `https://github.com/atobar-flow` Scrollytelling Storyboard (7 Scenes)

This storyboard defines the 7 visual scenes for the `https://github.com/atobar-flow` narrative experience.

| Scene | Title | Persona | Visual / Diagram Beat | Status Badge |
| :--- | :--- | :--- | :--- | :--- |
| **Scene 1** | **Shared BYOK & Per-Role / Per-User Routing** | `P1` Co-Founder / Founding Architect | Co-founders deposit KMS-encrypted BYOK keys into the Atobar Hub, routing costs per repo and per role today (`[AS-BUILT]`) and per invoking GitHub user on the roadmap (`[VISION]`). | `[AS-BUILT]` Per-Repo/Role / `[VISION]` Per-User |
| **Scene 2** | **Architecture by Jumbo Issue** | `P1` Founding Architect & `P2` Software Builder | A Jumbo Issue enters `POST /v1/events`. Spec-Sufficiency Gate (`J38`) routes either to `PLANNER` (posting a `flow-plan` grounded in the repo's Mermaid `SotaWiki`) or straight to `DEVELOPER`. | `[AS-BUILT]` Single Repo / `[VISION]` Multi-Repo |
| **Scene 3** | **Warm Worktrees & Plain-English Steering** | `P2` Software Builder | `PLANNER -> DEVELOPER` hands over on a warm Spot VM using isolated `git worktree` checkouts while streaming live telemetry. Builders course-correct long-running jobs with `@atobar-flow-agent`. | `[AS-BUILT]` |
| **Scene 4** | **Unattended Visual & Mobile QA** | `P2` Software Builder | Fresh `EVALUATOR` Spot VM runs Stage 1 `file:#L` checks and Stage 2 visual proof: X11/Playwright screenshots with `xwininfo` attestation today, plus Android Studio KVM emulator screenshots for mobile apps. | `[AS-BUILT]` Web X11 / `[VISION]` Android KVM |
| **Scene 5** | **Deterministic Metric Gate & Coalesced Knowledge Refresh** | `P1` Founding Architect & `P2` Software Builder | Pure `arbitrate()` verifies `flow-metrics.json` from GitHub Actions, squash-merges the PR (`auto_merge`), and triggers a coalesced Mermaid `SotaWiki` Knowledge Engine refresh (`J50`). | `[AS-BUILT]` |
| **Scene 6** | **Built-In Ledger & Proportional Contribution Split** | `P1` Co-Founder / Founding Architect | ATOBAR's built-in ledger records per-turn token spend (`[AS-BUILT]`) and combines compute spend with shipped Jumbo Issues/PRs to proportionally calculate Fiscal Share and Architectural Yield (`[VISION]`). | `[AS-BUILT]` Turn Ledger / `[VISION]` Price Catalog & Equity Ledger |
| **Scene 7** | **Goal Harvest & Zero-Lock-In Sunset** | `P1` Co-Founder / Founding Architect | Once `tenant_goals` targets are met, guardrails protect the default branch, and removing `flow-trigger.yml` leaves a clean, standalone GitHub repo with zero lock-in. | `[AS-BUILT]` |
