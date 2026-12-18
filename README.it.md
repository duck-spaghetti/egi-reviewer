# EGI Reviewer

**Italiano** | [English](README.md)

EGI Reviewer conserva uno strumento di verifica manuale in sola lettura per i
pacchetti dell’importer e i contratti storici di interpretazione per i consumatori
precedenti. **L’interpretazione Community nel Reviewer autonomo è deprecata**:
lo sviluppo attuale di Community appartiene all’app.

La CLI di triage confronta il testo italiano delle fonti con contatti, orari,
condizioni di accesso e costi strutturati e produce rapporti su lacune e dubbi.
Non scrive nel database, non risolve identità canoniche e non approva la pubblicazione.
Per l’esecuzione usa Python 3.11+ e la libreria standard.

- [Triage manuale e limiti](docs/triage.md)
- [Transizione Community e compatibilità](docs/transition.md)
- [Indice della documentazione](docs/README.md)
- [Sviluppo e controlli configurati](docs/contributing.md)
- [Istruzioni per gli agenti](AGENTS.md)

I moduli storici della libreria restano disponibili per compatibilità. La loro
presenza non autorizza un nuovo piano di sviluppo autonomo, esecuzioni a pagamento
di provider, revisione periodica pianificata o dismissione del repository.
L’uso manuale ed esterno attuale non è stato verificato in modo esaustivo.
