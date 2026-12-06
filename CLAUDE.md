# Memoria di progetto

## Decisioni aperte

### Costruire una mod per interagire con il sistema a 33 agenti (registrato 2026-12-06)
- **Problema:** con 33 agenti non è chiaro come interagire con il sistema. Così com'è
  è ingestibile ("un casino").
- **Principio:** o c'è un pensiero di *service & interaction design* dietro, o è
  impossibile interagire con il sistema. Il numero di agenti non è il valore:
  conta il modello di interazione.
- **Decisione:** costruire una **mod** (cioè un'estensione dell'interfaccia di Claude:
  pannello, comandi, status, hook) che renda il sistema navigabile.
- **Da definire prima di costruire:**
  1. Quali sono i 33 agenti e a quali job-to-be-done rispondono (inventario + clustering).
  2. Il punto d'ingresso unico: l'utente esprime l'intento, il sistema sceglie l'agente.
  3. Cosa deve essere visibile (chi sta lavorando, su cosa, cosa aspetta l'utente).
  4. Dove l'utente decide/approva e dove il sistema procede da solo.

#### Contesto dal handoff (Notion: "Handoff al service designer del sistema", 6/12/2026)
- Fonte di verità: la pagina Notion di handoff. Il dettaglio personale resta lì, non in questo repo pubblico.
- Agenti attivi davvero: 5, su Sonnet. Il resto sono plugin e skill installati. I "33" sono soprattutto rumore di superficie.
- Vincolo forte: per un periodo l'utente userà solo il telefono. Una mod dell'interfaccia di Claude
  gira sul desktop, quindi da sola non basta. L'interfaccia vera è "Lista di Elena" più i messaggi sul telefono.
- Problemi da risolvere con il design, in ordine:
  1. Silenzi non rilevati: un agente spento o rotto non avvisa nessuno. Serve un controllo di salute.
  2. Troppi canali: ogni output deve finire in "Lista di Elena" o sul telefono.
  3. Agenti legati al Mac: da evitare finché si lavora solo da telefono.
- Il piano di rifondazione è fermo. Non riaprirlo senza l'utente.
- Stile dei messaggi all'utente: italiano, frasi corte, domanda finale, "AI" e non "IA", niente trattino lungo, niente emoji.
