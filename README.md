# TrainBooking — Prenotazione Concorrente Posti Treno

Mini progetto sulla programmazione concorrente in **C# (.NET)**: centinaia di utenti virtuali (`Task`) prenotano in parallelo i posti sullo stesso treno, con mutua esclusione, gestione dei timeout di prenotazione e report finale dello stato del treno.

## Obiettivi principali

- **Concorrenza elevata:** simulazione di centinaia di richieste parallele sullo stesso treno.
- **Integrità dei dati (Zero Double-Booking):** sincronizzazione sull'accesso ai posti per garantire che nessun posto venga mai assegnato a due utenti diversi.
- **Gestione Timeout:** se una prenotazione avviata non viene completata entro `X` secondi, viene annullata automaticamente e il posto torna disponibile.
- **Output e Audit:** stampa della mappa finale del treno (posti liberi/occupati), elenco delle prenotazioni confermate e verifica delle invarianti di correttezza.

## Struttura del progetto

```text
Prenotazione_Ticket/
├── src/
│   └── TrainBooking/
│       ├── Models/
│       ├── Services/
│       ├── Workers/
│       └── Utilities/
├── docs/
│   ├── ARCHITECTURE.md
│   ├── REQUIREMENTS.md
│   ├── EXPERIMENTS.md
│   └── AI_USAGE.md
├── prompts/
│   ├── 01-project-definition.md
│   ├── 02-architecture.md
│   ├── 03-first-implementation.md
│   ├── 04-concurrency.md
│   └── 05-optimization.md
├── AGENTS.md
├── README.md
└── .gitignore
```

> **Stato attuale:** Fase 1 — Struttura generale e definizione architetturale (nessun codice ancora implementato).
