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
