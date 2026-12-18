# Reviewer development and verification

Owner: Reviewer maintainers. Scope is legacy/manual maintenance and compatibility;
read [transition](transition.md) before assigning Community work here.

## Existing environment and checks

`pyproject.toml` owns Python support, version, script and selected setuptools backend.
Runtime has no third-party dependency. Tests use standard-library unittest:

```sh
python3 -m unittest discover -s tests -t . -v
python3 scripts/check.py --profile quick --json
python3 scripts/check.py --profile complete --json
python3 scripts/check.py --profile integration --json
```

Configured Quick runs source tests. Complete/Integration also require the selected
setuptools 75.1.0/wheel environment, repeated byte-identical wheel builds, isolated
offline installation and installed-package tests from outside the source checkout.
The pinned shared tooling source and exact revision are in `.checks/tool-source.json`;
provide that checkout via `EGI_DEVTOOLS_SOURCE` if the default relative locator is
absent. Tool files must match the pin before execution. A fresh clone need not have
that external source or the build environment. Installation needs applicable scope.
Exit 0 means passed, 1 failed, 2 blocked; receipts/logs under `.local/` are ignored.
These commands describe configured checks; the owning task evidence records actual
runs and artifact identities.

[CI guidance](development-ci.md) retains the required-check identity and the boundary
between declarations and actual enforcement evidence. The explicitly approved
2026-12-18 CI follow-up updates the canonical tool pin to accept the current
Conventional Commit subjects without requiring an issue prefix. The shared validator
checks nonempty subjects and Git merge/revert structure; it does not enforce the
full Conventional Commits grammar. Contributors still follow the project's
Conventional Commits rule. Exact source-file verification and historical SHA
exceptions remain intact; no new exception or hook installation is introduced.
If a protected installed hook conflicts with the approved grant, surface it rather
than changing or bypassing the hook silently.

## Design principles

Measure performance claims; keep one owner per rule/contract; use narrow module
responsibilities; favor human-readable code and maintain affected documentation.
New/modified Python functions, methods and classes have responsibility docstrings;
maintain module summaries and package boundaries when touched. Preserve existing
style, tests and selected tools; legacy documentation gaps are separate work.
New dependencies, contracts, architectural changes and weaker acceptance need a
user decision. Use English for maintained docs/identifiers/commits.

## Verification boundaries

For approved code changes check actual source and installed-artifact behavior,
failures and compatibility at the changed seam. Controlled provider fixtures do not
prove model quality, billing outcomes or paid-call permission. For documentation
only, verify links/anchors, ownership, local instruction reachability, preserved
history and Markdown-only scope. Product tests/benchmarks are not required solely
for a guide edit. [Workflow](agents/workflow.md) governs final review and delivery.
