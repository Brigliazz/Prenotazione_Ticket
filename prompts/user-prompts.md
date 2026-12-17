# Storico Prompt Utente (Testo Originale)

Questo file raccoglie i prompt dell'utente esattamente come sono stati inviati, in ordine cronologico.

---

## Prompt 1 — `2026-12-17 12:40`

````text
Scenario: più utenti prenotano posti contemporaneamente sullo stesso treno. Chi arriva per primo prende il posto, gli altri ricevono "posto non disponibile".
Concorrenza: centinaia di utenti virtuali (task) che prenotano in parallelo
Sincronizzazione: lock sul database dei posti → nessun posto mai venduto due volte
Timeout: se la prenotazione non si conclude in X secondi, viene annullata e il posto si libera
Output finale: mappa del treno con posti occupati/liberi + lista di chi ha prenotato cosa
Questa è l'idea che ho pensato per un mini progetto sulla programmazione concorrente, ora dobbiamo ragionare insieme su come poter realizzare al meglio il progetto.
Struttura scheletro obbligatoria per il progetto:
SmartWarehouse/
│
├── src/
│   └── SmartWarehouse/
│       ├── Program.cs
│       ├── Models/
│       ├── Services/
│       ├── Workers/
│       └── Utilities/
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── REQUIREMENTS.md
│   ├── EXPERIMENTS.md
│   └── AI_USAGE.md
│
├── prompts/
│   ├── 01-project-definition.md
│   ├── 02-architecture.md
│   ├── 03-first-implementation.md
│   ├── 04-concurrency.md
│   └── 05-optimization.md
│
├── CLAUDE.md
│   oppure
├── AGENTS.md
│
├── README.md
├── .gitignore
└── SmartWarehouse.sln
Mi raccomando non partire a scrivere il codice senza esserti confrontato con me
````

---

## Prompt 2 — `2026-12-17 12:44`

````text
I nomi vanno riadattati al mio progetto quello era solo un esempio su un altro esercizio
per il resto potresti anche procedere ma non buttiamo tutto dentro subito, inziamo dalla struttura generale del progetto senza pero scrivere neanche una riga di codice
````

---

## Prompt 3 — `2026-12-17 12:49`

````text
manca la parte dove ti salci i prompt proprio come teli ho mandati crea il file .md
````
