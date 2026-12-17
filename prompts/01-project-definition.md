# 01 — Definizione del Progetto

## Obiettivo della fase
Definire lo scenario, i vincoli di concorrenza e la struttura generale del repository **TrainBooking**, adattando lo scheletro di riferimento al dominio della prenotazione ferroviaria prima di scrivere codice.

## Idea iniziale
- **Scenario:** più utenti prenotano posti contemporaneamente sullo stesso treno (`"posto non disponibile"` per chi arriva dopo).
- **Concorrenza:** centinaia di utenti virtuali (`Task`) in parallelo.
- **Sincronizzazione:** lock sul database dei posti per impedire la doppia vendita.
- **Timeout:** prenotazione annullata automaticamente e posto liberato se non conclusa entro `X` secondi.
- **Output finale:** mappa del treno (posti occupati/liberi) + elenco di chi ha prenotato cosa.

## Decisioni prese in questa fase
1. Adattamento dei nomi da `SmartWarehouse` a `TrainBooking` nella root [Prenotazione_Ticket](..).
2. Predisposizione della struttura completa di cartelle (`src/TrainBooking/...`, `docs/`, `prompts/`, `AGENTS.md`, `README.md`, `.gitignore`) senza codice applicativo.
3. Impostazione concettuale del modello a 2 fasi (`Available -> Reserved -> Booked` / `Available` su timeout) da raffinare nella Fase 2.
