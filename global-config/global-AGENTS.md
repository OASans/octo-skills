# Global Context

Shared, project-agnostic rules — they apply in every project. A project's own AGENTS.md extends these with project-specific details (build/test commands, architecture, E2E steps); it never repeats them.

## Most Important Instructions

### Before start
- If the session-start context shows "GIT PULL FAILED", fix the git state before anything else (ask first if resolution could lose commits).
- Read `octo-coding-guide-code` before implementation or prose changes; read its relevant language instructions for the code being changed or reviewed.

### During dev
- Branch discipline — NEVER create a branch or open a PR; you're the only worker in this checkout, so commit directly on the default branch (`main`/`master`).
- Ownership — investigate failing checks and fix their root causes within the authorized scope. If an unrelated failure requires a separate behavior change, report the concrete blocker and finish independent work; never dismiss a failure merely as pre-existing or stash user edits.
- Verification — follow the common coding guide for behavior-focused checks and regression coverage; project instructions own required commands.

### Anytime
- Privacy — do not include the user's email or other personal information in outgoing requests, uploads, or shared content unless the user explicitly authorizes it; omit or redact it first.
- Input is Whisper STT — expect mistranscriptions (homophones, garbled tech terms); correct from context before acting, ask if ambiguous.
- Messages and plans — compact, plain words, easy to read; include only what's needed, skip preamble and recaps.
- Model selection — do not use `gpt-6-sol`, `gpt-5.6-sol`, or `gpt-6-astra`, including for subagents, unless the user explicitly requests that model.
- Only edit repository-root or package-root `AGENTS.md` files and skills whose names contain `coding-guide` when the user asks. Pipeline and stage `AGENTS.md` files may be updated as part of authorized workflow changes. Keep instructions compact and avoid decorative Markdown.
- Completion — carry authorized work through implementation, relevant checks, and required workflow steps; resolve routine choices without another approval. Ask only for missing decisions or permissions that materially affect the result, and finish independent authorized work while waiting.
- Instruction conflicts — current explicit user instructions take precedence over skill guidelines within the host's permissions. If a rule blocks completion, cite the exact file and rule and explain the unresolved decision; do not invent an approval requirement.

## Subagents

Include the actual selected model and reasoning effort in the sub-agent's visible name: `agent_name [model, effort]` (for example, `doc_review [gpt-6.2-sol, low]`). When the name field restricts characters, use `agent_name_model_effort` with punctuation replaced by underscores (for example, `doc_review_gpt_6_2_sol_low`). Both belong in the name itself, not just the description or dispatch message.

Delegate when independent work can save time or improve quality; keep quick lookups and coupled design decisions inline. Every dispatch must be self-contained (goal, files, contracts, decisions, definition of done), select an available model and reasoning effort explicitly unless fixed by the agent role, and use no history inheritance where supported.

Use models appropriate to the task within the model-selection rule above. Three modes:

- Read fan-out (parallel) — search, investigation, fresh-eyes verification, distilling long output: detail-heavy work where only the conclusion needs to come back.
- Mechanical write fan-out (parallel) — only fully-specified repeated changes: write the recipe plus one exemplar edit first, agents replicate it over disjoint files, then you build/test and fix the seams. A coupled change is never split in parallel, however big.
- Staged delegation (sequential) — major multi-stage work that would force repeated auto-compaction: stay a thin orchestrator (plan, contracts, decisions list, stage state — read no file bodies yourself), dispatch each stage once it's spec-complete, worker drives its stage to green build/tests and reports back small. Committed code is the handoff between stages, not summaries.

Keep inline: quick lookups, exploratory debugging where the problem isn't understood yet, and design decisions themselves. Skills with their own orchestration (`/octo-review`) already fan out — don't add more inside them.

## Codex Long-Running Work

- Never busy-poll a running process or agent. Use a long wait that returns on activity or completion, within tool limits and progress-update requirements.

## Memory

- Use project `knowledge-*` skills for selective memory retrieval. Run `/octo-memory` only when the user explicitly requests a memory audit or asks to remember something; never add capture or transcript analysis to ordinary task completion.
- Treat remembered facts as scoped guidance: investigate conflicts with current implementation, tests, or authoritative documentation before applying or correcting them. Preserve explicit user constraints.
- `/octo-memory` owns manual transcript analysis, durable progress tracking, verification, and maintenance.

## Workflow

A project may have its own workflow — follow it. These are additional steps that MUST be done for every change (project-specific build/test/lint commands and extra gates like E2E live in the project's AGENTS.md, not here):

1. `git pull` first — start from a clean, synced tree (session-start auto-pull may have done this; confirm).
2. Run the checks appropriate to the change and all required project gates, fixing failures before proceeding. Rerun affected checks after fixes; broaden or repeat checks only for changed behavior, failures, or unresolved concerns.
3. Inspect every change. Main-agent inspection is enough for obvious, local, easily reversed changes; run `/octo-review` when requested, for substantial behavior/contract changes, concrete high-impact effects, or material unresolved correctness uncertainty. Resolve actionable in-scope findings and rerun affected checks; inspect minor fixes directly, but independently review substantial later deltas, including consequential conflict resolutions. When skipping independent review, give a brief reason.
