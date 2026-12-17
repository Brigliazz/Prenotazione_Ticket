# Architettura — TrainBooking

> Documento di lavoro (Fase 1): descrive la struttura logica prevista prima dell'implementazione.

## 1. Vista d'insieme dei moduli (`src/TrainBooking/`)

- **`Models/`**: modelli di dominio puri
  - `SeatStatus`: stato del posto (`Available`, `Reserved`, `Booked`).
  - `Seat`: identificativo, carrozza/numero, stato corrente, eventuale prenotazione attiva e timestamp di scadenza.
  - `Train`: collezione dei posti organizzati per carrozza.
  - `BookingResult` / `BookingRequest`: esito tipizzato (`Confirmed`, `Unavailable`, `TimedOut`, ecc.).
- **`Services/`**: gestione stato e sincronizzazione
  - Interfaccia di servizio prenotazioni (per poter confrontare strategie diverse in `EXPERIMENTS.md`).
  - Implementazione con **lock globale** (baseline) e con **lock granulare per posto** (ottimizzata).
  - Audit finale delle invarianti.
- **`Workers/`**: esecuzione concorrente
  - Simulatore di utenti virtuali (centinaia di `Task` paralleli con tempi di pagamento variabili e possibili retry).
  - Worker di pulizia/scadenza timeout che libera i posti in stato `Reserved` oltre il limite di `X` secondi.
- **`Utilities/`**: presentazione e telemetria
  - Rendering console della mappa del treno.
  - Stampa elenco prenotazioni confermate e statistiche di esecuzione.

## 2. Ciclo di vita di una prenotazione (bozza)

```text
Available ──[Reserve (atomica sotto lock)]──▶ Reserved (con ExpiresAt = now + X)
    ▲                                              │
    │                                              ├──[Confirm prima di X]──▶ Booked
    └──[Timeout scaduto / Worker / Annullamento]───┘
```

## 3. Punti ancora da definire prima del codice
- Parametri di default della simulazione (numero carrozze/posti, numero utenti virtuali, timeout `X`).
- Comportamento utenti in caso di `"posto non disponibile"` (singolo tentativo vs retry su altro posto).
- Eventuali test automatici / benchmark per confrontare lock globale vs lock per singolo posto.
