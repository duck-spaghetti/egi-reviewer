# Reviewer maintenance and Community transition

Owner: Reviewer maintainers for this compatibility library and manual CLI;
`duck-spaghetti/egi-app` owns current Community interpretation.

## Confirmed ownership

The project ADR 0014 amendment of 2026-11-28 moves Community interpretation into
the app. EGI-161's app successor is `app.backend.api.preparations.interpretation`
(commit `8ee07cb`, recorded migration reference). The app's approved documentation
collection is at local commit `da2986a17c308f50e9431880e7c38b74d8982ca2`,
`docs/adr/project/0014-prepare-in-app-interpret-in-reviewer-with-durable-jobs.md`.
These are repository/revision locators, not an installed package or published local commit.

| Retained Reviewer entrypoint | Current Community successor |
| --- | --- |
| `review.insertion.interpret`, field dictionary and evidence resolution | App interpretation package's corresponding insertion modules |
| `review.matching.make_context`, `propose`, `resolve_matches` | App interpretation matching used by preparation/moderation |
| `review.workbench.validate_request`, `interpret`, `normalize_label` | App interpretation workbench |
| `review.classification.propose`, `review.grouping.propose` | Corresponding app baselines and protocol fixtures |
| `egi-review triage`, `review.triage.triage` | Remain here for manual post-import package audits |

This is an ownership/disposition map, not a promise of drop-in compatibility with
all future app revisions. Inspect the selected app source and owned DB contracts
before changes. No app implementation or replacement runtime is installed here.

## Compatibility and residual use

Older app versions may still use the versioned library. Keep [insertion](insertion.md),
[matching](matching.md), [workbench](workbench.md), fixtures and package profile
available. They describe the retained 0.5.1 library and earlier explicit versions;
release wheel hashes/check results remain in the [archive](archive/README.md).
Old “pin this wheel”, pending feature tickets and CSV milestones describe their
original consumers, not current app instructions or a new Reviewer roadmap.

The November 28 repository search recorded no automated triage invocation in the
then-inspected app/importer/database/sources files. Past Helpinet/Scuolemigranti
manual reports exist in the workspace evidence. This dated search does not cover
other machines, external scripts or current manual use. EGI-62's proposed periodic
curation supplies no evidence of an installed job. No retirement or CLI deletion
is authorized.

Retain Italian text scans for omitted phones/emails/hosts, scoped hours, importer
`to_verify` days, access/intake/cost gaps and source-linked reports. A valid cited
Community proposal does not prove complete coverage of printed facts. Access/intake
can currently count as covered by any assertion; EGI-63 is a separate finer-coverage
decision. Preserve these limits in [manual triage](triage.md), rather than claiming
Community replaces all diagnostic behavior.

## Resuming maintenance

Identify actual consumers and the approved scope first. Changes to package contracts,
architecture, dependencies or weaker acceptance need a user decision. Community
feature work goes to the app; residual library/CLI fixes stay in a separately
approved maintenance scope with pertinent source and installed-package checks.
No runtime code, API, scheduler, provider, database or package release changes are
part of this documentation milestone.
