# promp.it Skill italiane, plugin di Claude

Questo plugin installa insieme dieci skill in italiano e il connettore [promp.it Finance](https://promp.it), che è già nell'elenco ufficiale dei connettori di Claude. Il connettore porta dentro Claude il registro di promp.it Finance, con più di 750 servizi finanziari di tutto il mondo. Confronta anche i conti deposito italiani per rendimento netto. Ogni numero ha la sua fonte ufficiale e la data in cui è stato verificato.

**Cosa usa il plugin.** Le skill sono solo testo: non eseguono programmi e non mandano dati da nessuna parte. Il plugin si collega a un solo server, `https://mcp.promp.it/mcp`, gestito da promp.it, e lo usa solo in lettura. Il server ha tre strumenti: cercare un servizio, aprirne la scheda e confrontare i conti deposito. Non chiede un account, legge solo dati pubblici, non salva niente su chi lo usa e non mostra contenuti sponsorizzati né link di affiliazione. Dà informazioni generali, non consulenza finanziaria.

**Privacy.** Come tratta i dati il connettore lo spiega la sua [informativa sulla privacy](https://mcp.promp.it/it/privacy), che c'è anche [in inglese](https://mcp.promp.it/privacy).

## Le dieci skill

- **cv-italiano** scrive il CV e la lettera di presentazione adattati all'annuncio di lavoro, senza inventare niente.
- **fantacalcio** aiuta con l'asta, la formazione e gli scambi, usando solo dati aggiornati.
- **fattura-elettronica** aiuta a compilare la fattura giusta e spiega perché il Sistema di Interscambio l'ha scartata.
- **forfettario** stima tasse e contributi di una partita IVA, con soglie e aliquote controllate sulle fonti ufficiali.
- **leggi-bando** riassume in una pagina un bando o un avviso pubblico, con scadenze e documenti da presentare.
- **lettore-contratti** legge contratti di affitto, di lavoro e di servizi e segna le clausole da cambiare o da chiarire.
- **revisore-tesi** controlla struttura, citazioni e bibliografia di una tesi, come farebbe un relatore paziente.
- **scrivere-alla-pa** scrive accessi agli atti, reclami e diffide pronti da mandare via PEC.
- **successione-documenti** spiega cosa fare dopo un lutto, entro quando e con quali documenti.
- **verifiche-scuola** prepara verifiche, griglie di valutazione e versioni facilitate per alunni con DSA o BES.

La raccolta completa, con gli zip da caricare su claude.ai e le istruzioni di installazione, è su [github.com/promp-it/skill-claude-italiane](https://github.com/promp-it/skill-claude-italiane).

## In English

This plugin bundles ten Italian-language skills (plain instructions, no code) and connects to one remote MCP server only, `https://mcp.promp.it/mcp`, run by promp.it, in read-only mode. The server exposes three read-only tools over the public promp.it Finance registry of more than 750 financial services. They search a service, open its profile, and compare Italian deposit accounts by net return. It needs no account, stores no user data, and shows no sponsored content or affiliate links. It gives general information, not financial advice. The privacy policy is at [mcp.promp.it/privacy](https://mcp.promp.it/privacy). The full collection is at [github.com/promp-it/skill-claude-italiane](https://github.com/promp-it/skill-claude-italiane).

## Licenza

Le skill sono pubblicate con la licenza [Creative Commons Attribuzione 4.0 Internazionale (CC BY 4.0)](LICENSE).
