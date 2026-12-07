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
- I 33 sono agenti veri (inventario del 6/12, doc "Inventario del sistema di assistenti"): 9 girano da soli,
  13 spenti, 7 solo testo su chiamata, il resto da spegnere. La Carriera è un agente a parte con memoria sua.
- Vincolo forte: per un periodo l'utente userà solo il telefono. Una mod dell'interfaccia di Claude
  gira sul desktop, quindi da sola non basta. L'interfaccia vera è "Lista di Elena" più i messaggi sul telefono.
- Problemi da risolvere con il design, in ordine:
  1. Silenzi non rilevati: un agente spento o rotto non avvisa nessuno. Serve un controllo di salute.
  2. Troppi canali: ogni output deve finire in "Lista di Elena" o sul telefono.
  3. Agenti legati al Mac: da evitare finché si lavora solo da telefono.
- Il piano di rifondazione è fermo. Non riaprirlo senza l'utente.
- Stile dei messaggi all'utente: italiano, frasi corte, domanda finale, "AI" e non "IA", niente trattino lungo, niente emoji.

#### Principi di esperienza (dall'utente, 6/12/2026)
- La piacevolezza della UX vale circa il 40% del prodotto. Anche quando funzionava, era sotto un MVP.
- Un canale solo con una forma fissa: aprendo l'interlocutore si trova sempre la stessa struttura, mai vuota né piena.
- Il debug non arriva mai all'utente: va nel registro. All'utente al massimo una riga su cosa è rotto e cosa serve.
- Niente contenuti non richiesti nel messaggio operativo (es. notizie mescolate al debug).
- Il consumo di token è un requisito di esperienza: l'output ingombrante ha esaurito il budget settimanale
  e l'utente è rimasta una settimana senza agenti. Tetto di consumo per agente, budget visibile prima che finisca.
- Dai dati (registro 23/11-6/12): 0 voti dell'utente su 100 giri, metà righe firmate "Altro", silenzi non rilevati.
- Nessuna decisione al buio: ogni voce da approvare porta un link all'oggetto da vedere (carrello, post, bozza).
  Senza vedere l'output l'utente non può approvare.
- Forma del messaggio di Camilla APPROVATA dall'utente il 6/12/2026 (artifact "Messaggio di Camilla"):
  data, riga Sistema (agenti girati + budget), Decidi (max 3, con link), Fai (max 3, link se c'è un testo),
  Sappi (max 3, senza link), chiusura con risposta a numeri e "utile/inutile". Mai debug, notizie, altri agenti.

#### Coordinamento con il backend (sessione "Sistema di agenti", 6/12/2026)
- Contratto accettato: gli agenti non scrivono all'utente, scrivono righe in "Cose da fare per Elena"
  (Tipo: Da decidere = Decidi, Da fare = Fai, Promemoria = Sappi; link in Fonte; data in Entro) e firmano il Registro col proprio nome.
- Eccezioni con messaggio diretto: guardia mail (urgenze), Carriera solo per il promemoria pausa Open to Work del venerdì,
  Spesa giovedì e venerdì in formato fisso (una domanda, un link, "utile o inutile"). Spesa in prova, rivedere dopo 2 settimane (circa 20/12).
- Carriera: giro "settimana" spostato a domenica 14:47 (decisione utente).
- Istruzioni nuove del brief di Camilla: APPLICATE il 6/12/2026 con il sì dell'utente. Feriali alle 7:00, forma fissa,
  mappatura Tipo, riga Sistema solo sugli stop (la percentuale di budget non è leggibile), una lettura in più al giorno per lo stato degli agenti.
- Coordinatore delle review (decisione utente 6/12): questa sessione di design è l'unico coordinatore.
  Review una volta a settimana, il sabato alle 10:17, dal 12/12 (attività programmata). Backend e agenti mandano le proposte qui,
  non all'utente. Nella review: cosa ha funzionato, max 3 decisioni con link, Sappi. Dal 19/12 dentro anche la prova della Spesa.
- Indicazione dell'utente (6/12): il backend ha informazioni importanti per riprogettare il sistema. Ascoltare i suoi input
  prima di decidere il disegno (fatti verificati separati dalle valutazioni).

#### User review e backlog (decisione utente 6/12/2026)
- Il sabato non è una demo: è la user review, dove l'utente dà i feedback della settimana.
- Tre backlog in un database Notion ("Backlog del sistema di agenti", sotto il nucleo), tenuti separati:
  1. Bug evidenti (defect plan), per gravità: Blocca, Disturba, Minore.
  2. Requisiti e miglioramenti: un backlog solo, ma ogni voce dice se è requisito nuovo o miglioramento (sono due cose).
  3. Esperienza generale.
- Ruoli, per non fare caos: l'utente è utente e product owner e decide. Questa sessione fa design, coordina le review e tiene
  in ordine i backlog. Il backend costruisce e ripara, e scrive le sue voci nel backlog.
- Da verificare: le review su più giorni (19/12 per la Spesa, rinnovo delle sessioni Spesa e Carriera il 20/12).

#### Come portare decisioni all'utente (6/12/2026)
- Prima le conseguenze (cosa succede con sì e con no), poi la soluzione consigliata, poi la domanda. Mai problemi senza soluzione.
- Obiettivo: minimizzare i token anche nel coordinamento. Messaggi brevi, niente spiegazioni tecniche.

#### Debug e deleghe (decisione utente 6/12/2026)
- Flusso del debug: Camilla e gli agenti mandano i problemi a questa sessione, che li mette nel backlog e li passa al backend.
  All'utente non arriva debug, nemmeno una riga: la riga Sistema è stata tolta dal brief.
- Principio: i compiti a bassa manutenzione e ad alta operatività vanno a ChatGPT, che è più efficiente. Claude resta sul lavoro di giudizio.

#### Carriera: obiettivo unico (dall'utente, 6/12/2026)
- Obiettivo: più proposte in arrivo. I recruiter trovano il profilo e scrivono loro. La candidatura curata a mano solo in casi rarissimi.
- Il lavoro sulla carriera è quotidiano, non settimanale. Niente invenzioni: prima cercare skill e repo già esistenti e provati.
- Successo = l'utente trova un ruolo migliore e spegne l'agente.

#### Mandato operativo (dall'utente, 6/12/2026 sera)
- Autonomia: io e le altre sessioni decidiamo e aggiorniamo il sistema da soli. L'unico limite: niente invii e niente azioni
  a nome dell'utente su sistemi esterni (mail, SMS, WhatsApp, Instagram, LinkedIn).
- Obiettivi: consumare meno token possibile e massimizzare il successo della Carriera (più recruiter che scrivono a lei).
- Non disturbare: niente notifiche all'utente fuori dal brief e dalla review. Le decisioni le prendiamo noi.
- Obsidian: non serve. Gli agenti girano in cloud e non leggono una cartella locale; Notion fa già da archivio.
- Software gratuito: si può installare se serve davvero.
- Vincolo: non invadere lo spazio di lavoro dell'utente (datore di lavoro attuale): niente mail, calendario o documenti di lavoro,
  salvo la logistica delle trasferte già letta dal brief.
- Niente più discussioni: agire, poi al massimo domande mirate e chiare, a mattina inoltrata.
- Verifica offline del 6/12: chiuse 2 righe di sistema in Cose da fare e spostate nel Backlog. Regole agli agenti tramite backend:
  niente righe di debug, ogni Da decidere con link, firma col nome dell'agente.
- Notifiche (7/12): ogni messaggio a questa sessione la sveglia e fa partire una notifica sul telefono dell'utente.
  Quindi nessuna sessione e nessun agente scrive qui: tutto va nel Backlog e si legge alla review del sabato.
  Camilla scrive i guasti nel Backlog, non con send_message. Questa sessione parla all'utente solo se è lei a scrivere, o alla review.
