# EGI Reviewer instructions

Local baseline: **EGI-DOCS-1**, adopted 2026-12-18; [adoption](docs/agents/baseline.md)
records the source revision, specializations and preserved policy. These instructions
are sufficient in a standalone clone; parent paths or personal skills are optional.

## Authority and scope

Follow the approved specification, task set, mode and delivery grant. Preserve
unrelated work, evidence and existing environments. Implement internal details,
verify/correct in-scope issues and maintain affected docs. Return new dependencies,
architecture/public API/schema changes, expanded scope and weaker acceptance to
the user for a decision. Reuse decisions only within their approved scope.

Reviewer owns residual manual triage and legacy compatibility. Current Community
interpretation belongs to the app; read the transition before assigning work.
Existing code grants no new roadmap, retirement or paid-call authority.

Feature work follows the local [development cycle](docs/agents/workflow.md), with
user gates between phases. Choose mode once per milestone: whole-set with final
in-depth review by default, stepwise for large/risky sets; preserve agreed modes.
Push, PR/MR publication, merge, deployment, repository/settings changes and
destructive actions need explicit assignment-scoped authorization. Local pre-deploy
commits follow Conventional Commits; checks establish readiness, not a local commit
gate. Use the user's Git identity without AI co-author/generated-by attribution.

## Read when relevant

- Before domain work or maintenance, read [context](docs/agents/context.md), the
  [human index](docs/README.md) and the relevant owned contract/profile.
- Before entering a cycle phase, verifying completion or delivery, read
  [workflow](docs/agents/workflow.md).
- Before first edit, resuming or coordinating contributors, read
  [planning and collaboration](docs/agents/planning-and-collaboration.md).
- Before designing, implementing or reviewing code/docs, read
  [standards](docs/agents/standards.md) and its human conventions.
- Before tracker changes, read [tracker](docs/agents/issue-tracker.md).
- Before maintaining/moving documentation, read
  [documentation ownership](docs/agents/documentation.md).

## Completion and protected governance

Establish evidence for the actual changed state, run pertinent configured checks,
maintain affected docs and report missing prerequisites/limitations. Configuration
or historical results alone do not prove success. Independent review is required
for code, contract and agent-policy changes before user acceptance; eligible
factual/format-only changes may use explicitly declared self-review.
Changed permission, checkpoint, retention or acceptance policy requires a user
decision and review of affected copies. No silent policy synchronization.
In-scope read-only review may be delegated; parallel editing requires agreed
file/interface/resource ownership. Delegates inherit the assignment's limits.
Use English for maintained docs, identifiers and commits; discuss in Italian.
