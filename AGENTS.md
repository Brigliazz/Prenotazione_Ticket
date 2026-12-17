# AGENTS.md — Linee guida di sviluppo per TrainBooking

Questo file definisce il contesto e le regole operative per lavorare sul progetto **TrainBooking** (repository `Prenotazione_Ticket`).

## Contesto del progetto

- **Linguaggio / Piattaforma:** C# / .NET (console application).
- **Tema:** Simulazione concorrente di prenotazione posti su treno con gestione di race condition, lock, timeout e audit finale.
- **Namespace previsto:** `TrainBooking` (`src/TrainBooking/`).

## Organizzazione dei moduli

- `src/TrainBooking/Models/`: entità di dominio (es. treno, carrozza, posto, stato prenotazione, richiesta/esito).
- `src/TrainBooking/Services/`: logica di business, repository in-memory dei posti e meccanismi di sincronizzazione.
- `src/TrainBooking/Workers/`: simulatori di utenti virtuali concorrenti e worker di scadenza/rilascio timeout.
- `src/TrainBooking/Utilities/`: stampa mappa del treno, formattazione report e metriche/audit.
- `docs/`: requisiti, architettura, esperimenti di concorrenza e log sull'uso dell'AI.
- `prompts/`: diario strutturato dei prompt e delle fasi evolutive del progetto.

## Regole operative

1. **Procedere per fasi:** confrontarsi prima sulle scelte architetturali e mantenere separati progettazione, implementazione base, concorrenza e ottimizzazione.
2. **Correttezza prima di tutto:** nessun posto deve poter risultare assegnato a più di un utente; verificare sempre le invarianti a fine esecuzione.
3. **Niente codice bloccante durante attese simulate:** i lock sulle strutture condivise devono coprire solo le transizioni atomiche di stato, mai i tempi di attesa/pagamento simulati.
4. **Documentazione allineata:** aggiornare `docs/` e `prompts/` man mano che si completano le fasi, salvando i prompt ricevuti dall'utente testualmente (verbatim) in `prompts/user-prompts.md`.
