# PRD: douchouchou-trellis JasonLiao Workflow Adoption

## 0. Document State

- Date: 2026-05-28
- Repository: `mindfold-trellis-main`
- Branch: `lwj_dev`
- Upstream baseline: `mindfold-ai/Trellis@main`
- Baseline commit: `b30b63eec13a620a5286bf1cb6e47958550eb291`
- Deliverables in this task:
  - PRD: `.trellis/tasks/05-28-jasonliao-workflow-adoption/prd.md`
  - Diagram source: `assets/jasonliao-workflow.svg`
  - Diagram image: `assets/jasonliao-workflow.png`

## 1. Product Goal

Turn this Trellis fork into `douchouchou-trellis`, an internal npm package for Jason Liao's software development workflow.

The product must preserve Trellis' lightweight workflow for small work while adding a heavier `jasonliao-*` workflow for complex feature development, architecture changes, code review, Human-in-the-loop testing, and durable knowledge capture.

The core design decision is path abstraction: future workflow integrations should mostly align document storage roles, not rewrite every skill. Skills should read artifact roles such as `knowledge_base`, `task_outputs`, and `developer_workspace` instead of hard-coding project-specific directories.

## 2. Official Trellis Constraints

This PRD is anchored to the current Trellis docs:

- Trellis docs index: <https://docs.trytrellis.app/>
- Beta custom workflow: <https://docs.trytrellis.app/beta/advanced/custom-workflow>
- Beta custom skills: <https://docs.trytrellis.app/beta/advanced/custom-skills>
- Beta configuration: <https://docs.trytrellis.app/beta/advanced/configuration>
- Beta everyday use: <https://docs.trytrellis.app/beta/start/everyday-use>

Relevant constraints from the docs:

1. `.trellis/workflow.md` is the proper customization surface for phases, skill routing, per-turn breadcrumbs, and the task command catalog.
2. `[workflow-state:STATUS]` blocks are parsed at runtime; hook scripts should stay parser-only.
3. Custom workflow states can be plain `task.json.status` strings as long as matching workflow-state blocks exist.
4. Custom skills are the primary extension point for reusable workflow phases.
5. `.trellis/config.yaml` is shared team configuration and must not contain secrets or per-machine identity.
6. `trellis-update-spec` promotes durable learnings into `.trellis/spec/`.

## 3. Naming Policy

### 3.1 Product and Package Names

Requested target product name:

- `douchouchou-trellis`

Recommended npm package names:

- CLI: `@douchouchou/trellis`
- Core, if retained or introduced later: `@douchouchou/trellis-core`

Open spelling risk:

- Existing local work in the sibling repo used `duochouchou`.
- This PRD follows the latest requested spelling, `douchouchou`.
- Before package rename work starts, freeze one spelling across repository name, npm scope, README, release scripts, lockfile, and generated templates.

### 3.2 Binary Names

Recommended first release:

- Keep `trellis`
- Keep `tl`

Optional coexistence release:

- Add `douchouchou-trellis`
- Add `dtl`

The first release should avoid extra binaries unless the team must install upstream Trellis and the internal fork side by side.

### 3.3 Workflow Names

All heavy workflow assets must use `jasonliao-*`.

Required names:

- `jasonliao-product-def`
- `jasonliao-brainstorm`
- `jasonliao-plan`
- `jasonliao-review`
- `jasonliao-test`
- `jasonliao-compound`

Legacy project-specific prefixes such as `nkdate-*` must not be used for the reusable internal product.

## 4. Users and Jobs

### 4.1 Primary Users

- Jason Liao: needs a repeatable AI-assisted engineering workflow across repos.
- Internal team developers: need a shared process that does not overburden small fixes.
- AI coding agents: need stable task artifacts, spec paths, workflow states, and checklists.

### 4.2 Jobs To Be Done

Small fix:

- Create or skip a Trellis task based on the current turn.
- Draft a minimal `prd.md` only if a task is needed.
- Implement, verify, update spec if useful, and finish.

Complex feature:

- Clarify product intent.
- Convert intent into PRD and technical plan.
- Implement through Trellis' existing implementation/check loop.
- Run bounded review rounds.
- Produce a Human-in-the-loop test SOP.
- Persist reusable learnings into the configured knowledge base.

## 5. Workflow Model

### 5.1 Light Workflow

Use Trellis' native flow:

```text
no_task
  -> planning
  -> in_progress
  -> completed/archive
```

Light workflow artifacts:

```text
.trellis/tasks/{task}/
  task.json
  prd.md
  implement.jsonl
  check.jsonl
```

### 5.2 JasonLiao Heavy Workflow

Add a heavy branch:

```text
no_task
  -> planning
  -> in_progress
  -> in_review
  -> in_test
  -> completed/archive
```

Heavy workflow artifacts:

```text
.trellis/tasks/{task}/
  task.json
  product-definition.md
  prd.md
  design.md
  implementation-plan.md
  implement.jsonl
  check.jsonl
  review/
    round-01.md
    round-02.md
  test-sop/
    scope.md
    checklist.md
    execution-log.md
    findings.md
  learnings.md
```

### 5.3 Routing Criteria

Default to the light workflow when the task is local, low-risk, and clear.

Route to the heavy workflow when any of these are true:

- More than one subsystem is affected.
- The change touches architecture, API contracts, data model, privacy, auth, payments, LLM trust boundaries, or deployment.
- The user asks for a feature, design, PRD, testing SOP, or review loop.
- Manual acceptance is necessary.
- The result should become a long-term team convention.

The user may override routing, but the assistant must state material risk before accepting a light-flow override for risky work.

## 6. Artifact Role Contract

### 6.1 Why This Exists

Hard-coded paths make workflow integration brittle. The same skill should work in different repositories when the project config maps its knowledge base and task outputs.

Example anti-pattern:

```text
Read institutional learnings from docs/solutions/
```

Target pattern:

```text
Read institutional learnings from artifact role knowledge_base.
Default primary path: .trellis/spec/
Optional fallback paths may include docs/solutions/.
```

### 6.2 Proposed Config Shape

Add an optional section to `.trellis/config.yaml`:

```yaml
artifact_roles:
  knowledge_base:
    primary:
      - .trellis/spec/
    fallback:
      - docs/solutions/
    write_policy: primary_only
  task_outputs:
    primary:
      - .trellis/tasks/
  developer_workspace:
    primary:
      - .trellis/workspace/
  decisions:
    primary:
      - .trellis/spec/decisions/
    fallback:
      - docs/decisions/
```

Default behavior when this section is absent:

- `knowledge_base -> .trellis/spec/`
- `task_outputs -> .trellis/tasks/`
- `developer_workspace -> .trellis/workspace/`

### 6.3 Read and Write Rules

Skills may read both primary and fallback paths.

Skills write only to primary paths unless the config explicitly allows otherwise.

Config must never include secrets, tokens, personal absolute paths, or per-machine identity.

## 7. Required Skills

| Skill | Trigger | Output |
| --- | --- | --- |
| `jasonliao-product-def` | User asks for a complex feature, product framing, or ambiguous goal | `product-definition.md` |
| `jasonliao-brainstorm` | Heavy workflow requirements need structure | `prd.md` |
| `jasonliao-plan` | Requirements are clear enough for technical planning | `design.md`, `implementation-plan.md` |
| `jasonliao-review` | Implementation is ready for review | `review/round-XX.md` |
| `jasonliao-test` | Review is passed and manual acceptance is required | `test-sop/*` |
| `jasonliao-compound` | Task produced reusable knowledge | `.trellis/spec/**` or configured `knowledge_base` |

Skill authoring requirements:

- Each skill has `SKILL.md` with YAML frontmatter.
- Description must describe the trigger condition, not merely the skill identity.
- Steps must name the files to read before acting.
- Output format must be fixed enough to make results comparable across runs.
- Canonical shared templates should live under `packages/cli/src/templates/common/skills/`.
- Platform-specific configurators should copy or adapt skills into the correct platform folders.

## 8. Workflow State Requirements

### 8.1 States

Existing states stay valid:

- `no_task`
- `planning`
- `planning-inline`
- `in_progress`
- `in_progress-inline`
- `completed`

New heavy states:

- `in_review`
- `in_test`

### 8.2 State Transition Options

Minimal implementation:

- Add `[workflow-state:in_review]` and `[workflow-state:in_test]` blocks to `.trellis/workflow.md`.
- Set `task.json.status` to those custom strings when transitioning.

CLI-supported implementation:

- Add `task.py review <task>`.
- Add `task.py test <task>`.

Recommendation:

- Use the minimal custom-status approach first if only the workflow needs proof.
- Add dedicated commands after the state contract and tests are stable.

### 8.3 Breadcrumb Rules

Keep breadcrumbs short. They are injected every turn.

`in_review` should remind the AI to:

- Read the diff.
- Run `jasonliao-review`.
- Write `review/round-XX.md`.
- Keep blocker findings separate from optional notes.

`in_test` should remind the AI to:

- Run `jasonliao-test`.
- Generate test SOP.
- Mark human-only steps as pending until a human reports execution.

## 9. Review Design

Review is a bounded loop, not a second implementation phase.

Each round must classify findings:

- Blocker: must fix before test.
- Should-fix: fix unless there is a documented tradeoff.
- Optional: improvement, cleanup, or future work.

Review dimensions:

- Correctness.
- Architecture and layering.
- Security and privacy.
- Test coverage.
- Maintainability and simplicity.
- Workflow compliance.

Maximum rounds: 5.

If a blocker remains after 5 rounds, stop and surface the unresolved risk.

## 10. Human-in-the-loop Test SOP

`jasonliao-test` must distinguish AI-verifiable checks from human-executed checks.

Required files:

- `test-sop/scope.md`
- `test-sop/checklist.md`
- `test-sop/execution-log.md`
- `test-sop/findings.md`

Rules:

- AI can mark automated checks as passed only after running or inspecting evidence.
- Human-only steps remain `pending-human` until the user reports the result.
- Failed human steps must route back to implementation or review.

## 11. Package Rename Requirements

Rename work must cover:

- Root `package.json`.
- Package-level `package.json` files.
- `pnpm-lock.yaml`.
- README and package README.
- Release scripts.
- Manifest continuity checks.
- Generated docs and templates.
- Repository metadata.

Rename work must not change workflow logic in the same commit unless the change is mechanically required by the package name.

## 12. Diagram Requirement

The new diagram should mirror the existing Trellis workflow image style:

- Black and white.
- Numbered boxes.
- Decision diamond.
- Dashed notes.
- Separate light and heavy lanes.
- Explicit quality gates.
- Final `/trellis:finish-work` box.

Output files:

- `assets/jasonliao-workflow.svg`
- `assets/jasonliao-workflow.png`

## 13. Acceptance Criteria

Naming:

- [ ] No planned reusable skill uses `nkdate-*`.
- [ ] Heavy workflow assets use `jasonliao-*`.
- [ ] Final spelling is frozen before npm rename.

Workflow:

- [ ] Light flow still works as Trellis native flow.
- [ ] Heavy flow can represent `planning -> in_progress -> in_review -> in_test -> completed`.
- [ ] Workflow customizations are centered in `.trellis/workflow.md`.
- [ ] Custom statuses have matching `[workflow-state:*]` blocks.

Skills:

- [ ] Each `jasonliao-*` skill has a clear trigger description.
- [ ] Each skill reads artifact roles rather than hard-coded project paths.
- [ ] `jasonliao-plan` reads `knowledge_base`, defaulting to `.trellis/spec/`.

Testing:

- [ ] Review loop writes round files.
- [ ] Test SOP distinguishes AI checks from human-only checks.
- [ ] Existing Trellis regression tests pass after implementation work begins.

Docs and Diagram:

- [ ] PRD exists under `.trellis/tasks/05-28-jasonliao-workflow-adoption/`.
- [ ] PNG workflow diagram exists under `assets/`.
- [ ] Diagram source is committed beside the PNG.

## 14. Implementation Phases

Phase 0: Freeze names.

- Decide `douchouchou` vs existing `duochouchou`.
- Decide npm scope.
- Decide whether to keep only `trellis` / `tl`.

Phase 1: Planning artifacts.

- Land this PRD.
- Land workflow diagram.
- Record docs references.

Phase 2: Workflow config.

- Add artifact roles to `.trellis/config.yaml`.
- Update `.trellis/workflow.md` with light/heavy routing.
- Add `in_review` and `in_test` workflow-state blocks.

Phase 3: Skills.

- Add `jasonliao-*` common skill templates.
- Add platform adaptation where needed.
- Verify generated project surfaces.

Phase 4: State transition hardening.

- Decide manual custom status vs task.py commands.
- Add regression tests for workflow-state parsing.
- Add validation for heavy workflow task artifacts.

Phase 5: Rename and release chain.

- Rename package metadata.
- Update lockfile and release scripts.
- Run build, test, typecheck, and release preflight.

## 15. Open Questions

1. Is the final spelling `douchouchou` or `duochouchou`?
2. Should the npm scope be public, private, or organization-internal?
3. Should this fork keep AGPL-3.0-only distribution semantics exactly as upstream?
4. Should `in_review` and `in_test` be manual custom statuses first, or dedicated `task.py` commands immediately?
5. Should `docs/solutions/` remain a fallback path for legacy projects?
6. Should the heavy workflow be installed by default or enabled through config?

## 16. Current Recommendation

Implement this as a Trellis-native workflow fork:

- Keep the simple Trellis workflow intact.
- Add JasonLiao heavy workflow through `.trellis/workflow.md`, `jasonliao-*` skills, and artifact roles.
- Treat hooks as parsers and dispatch plumbing, not as the place to encode workflow policy.
- Keep `.trellis/spec/` as the primary long-term knowledge base.
- Delay package rename until the spelling decision is frozen.
