---
name: to-spec
description: Turn an agreed plan or current conversation into a project spec. Use when the user says /to-spec, names a version to specify, or asks to turn a discussion into a spec.
---

# To Spec

1. Read the agreed discussion and inspect the affected code. Use the current project's instructions, domain glossary, ADRs, and existing acceptance checks where available. Verify facts that affect the proposal. Carry unresolved decisions into the spec as open questions.
2. Follow the project's spec location and template when it has them. For a local `tickets` tracker, use the explicitly named version or the working version shown by `tickets use`. Write `docs/<version>/spec/SPEC-<version>-<slug>.md`. If no tracker exists and the user supplied the version, run `tickets init <version>` from the project root. If a required version remains unknown, ask for it.
3. Use the following sections when the project has no template. Keep requirements traceable to the user's decisions, with observable acceptance criteria.

   - **Problem and outcome** — who needs what, and why.
   - **Decisions and verified facts** — the agreements, constraints, and evidence.
   - **Safety Rules** — project rules relevant to this work. Record approved exceptions with their source.
   - **Scope and workflow** — what users will be able to do, including failure and edge cases.
   - **Implementation decisions** — the responsibilities and interfaces that matter to the feature.
   - **Testing decisions** — observable checks through normal entry points, and any checks that need a person or device.
   - **Out of scope and open questions** — omitted work and decisions still pending.

Set `Status: ready-for-agent` for an agreed spec that is ready to implement. Update the project's version index if it has one and link the finished spec in your reply.
