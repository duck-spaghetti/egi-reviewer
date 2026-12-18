# Manual package triage

Python 3.11+ and the standard library only.

```sh
python3 -m review.cli triage ~/egi-runtime/runs/scuolemigranti/RUN [--show 5]
```

It writes `<root>/reviews/<source>/<run>/triage.json` beside `<root>/runs/`, outside Git,
and `triage.md` next to it: counts, then one section per service with its link and what
is missing, each with the words that say it. A run elsewhere needs `--out FILE`.

| In the document | Meaning |
| --- | --- |
| `gaps` | The text has it, the field does not: a phone, email or host absent from the contacts; hours of a scope with no stated day; requirements, intake or cost with no value at all |
| `doubts` | Days the importer itself left to verify |
| `value` `snippet` `path` | What was found, the words around it, where in the record |

Whole-hour ranges such as `lunedì 9-13` require the same day context as clock times.
Hours carry a scope, named by the nearest word before the time on the same line:
`intake` (segreteria, accoglienza, ricevimento, sportello, iscrizioni), `contact`
(telefonare, tel), otherwise `service` (opening or courses; the importers' `lessons` count
as `service`). Requirements (`access`: documents, permits, residence, age…) are kept apart
from `intake`, how to get in (appointment, booking, registration, referral).

A phone printed as `06 45460313/4` is kept as `0645460313/4`: it may be two numbers, and
the triage never joins or splits it. Requirement words after "supporto", "rilascio",
"richiesta" and similar name something the service offers, not a condition.

Limits: requirements, intake and cost count as covered when any value is stated; a
dedicated follow-up (EGI-63) will clarify access-condition coverage before changing
that behavior. This correction does not change those coverage rules. A
scope word further than 200 characters back, or on another line, is not seen. Signals exist for Italian only. Sources still in the importer's `legacy/` have no
package and are not covered.


## Evidence and authority

Owner: Reviewer maintainers. [Review profile](../review/profile.md) defines the
packaged domain/quoting profile; it is not repository agent governance. CLI input
requires a retained importer run containing `package.json` and `run.json`; a fresh
clone supplies no real run. Report writes need an assignment-owned output path.
The diagnostic never settles canonical facts or returns findings as accepted curation.
Current Community ownership and unknown external consumers are in [transition](transition.md).
