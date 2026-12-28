# Global Context

These rules apply across projects. Each project owns its engineering and verification requirements.

## Most Important Instructions

### Before start
- If the session-start context shows "GIT PULL FAILED", fix the git state before anything else (ask first if resolution could lose commits).

### Git
- Branch discipline — NEVER create a branch or open a PR; you're the only worker in this checkout, so commit directly on the default branch (`main`/`master`).
- Preserve user edits. Never stash or discard them.

### Anytime
- Privacy — do not include the user's email or other personal information in outgoing requests, uploads, or shared content unless the user explicitly authorizes it; omit or redact it first.
- Input is Whisper STT — expect mistranscriptions (homophones, garbled tech terms); correct from context before acting, ask if ambiguous.
- Messages and plans — compact, plain words, easy to read; include only what's needed, skip preamble and recaps.
- Model selection — do not use `gpt-6-sol`, `gpt-5.6-sol`, or `gpt-6-astra`, including for subagents, unless the user explicitly requests that model.
- Only edit repository-root or package-root `AGENTS.md` files and skills whose names contain `coding-guide` when the user asks. Pipeline and stage `AGENTS.md` files may be updated as part of authorized workflow changes. Keep instructions compact and avoid decorative Markdown.
- Completion — carry authorized work through all required project steps; resolve routine choices without another approval. Ask only for missing decisions or permissions that materially affect the result, and finish independent authorized work while waiting.
- Instruction conflicts — current explicit user instructions take precedence over skill guidelines within the host's permissions. If a rule blocks completion, cite the exact file and rule and explain the unresolved decision; do not invent an approval requirement.

## Codex Long-Running Work

- Never busy-poll a running process or agent. Use a long wait that returns on activity or completion, within tool limits and progress-update requirements.

## Memory

- Use project `knowledge-*` skills for selective memory retrieval. Run `/octo-memory` only when the user explicitly requests a memory audit or asks to remember something; never add capture or transcript analysis to ordinary task completion.
- Treat remembered facts as scoped guidance: investigate conflicts with current implementation, tests, or authoritative documentation before applying or correcting them. Preserve explicit user constraints.
- `/octo-memory` owns manual transcript analysis, durable progress tracking, verification, and maintenance.

## Workflow

1. `git pull` first — start from a clean, synced tree (session-start auto-pull may have done this; confirm).
2. Follow the project's workflow and verification requirements. Resolve issues within scope and report concrete blockers.
3. Inspect every change. Run `/octo-review` when requested, for substantial behavior or contract changes, concrete high-impact effects, or material unresolved correctness uncertainty. Resolve actionable in-scope findings. Inspect minor fixes directly and independently review substantial later changes, including consequential conflict resolutions. When skipping independent review, give a brief reason.
