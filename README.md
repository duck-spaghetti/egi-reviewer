# EGI Reviewer

[Italiano](README.it.md) | **English**

EGI Reviewer retains a read-only manual audit tool for importer packages and legacy
interpretation contracts for older consumers. **Standalone Community interpretation
is deprecated**: current Community development belongs to the app.

The triage CLI compares Italian source text with structured contacts, schedules,
access and costs and writes gap/doubt reports. It does not write to the database,
resolve canonical identities or approve publication. Runtime uses Python 3.11+
and the standard library.

- [Manual triage and limitations](docs/triage.md)
- [Community transition and compatibility](docs/transition.md)
- [Documentation index](docs/README.md)
- [Development and configured checks](docs/contributing.md)
- [Agent instructions](AGENTS.md)

Legacy library modules remain for compatibility. Their presence authorizes no new
standalone roadmap, paid provider run, scheduled curation or repository retirement.
Current external/manual usage has not been exhaustively verified.

<!-- Retained incoming fragments; use the documentation index for current content. -->
<a id="development-ci--egi-139"></a>
<a id="current-development-checks--egi-133"></a>
<a id="earlier-component-setup-and-evidence"></a>
<a id="test"></a>
<a id="community-text-interpretation"></a>

<a id="triage"></a>
