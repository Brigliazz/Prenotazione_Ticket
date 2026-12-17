# Requisiti del Progetto — TrainBooking

## 1. Scenario
Più utenti prenotano contemporaneamente posti sullo stesso treno. Chi arriva per primo ottiene il posto; le richieste concorrenti sullo stesso posto già impegnato ricevono risposta di `"posto non disponibile"`.

## 2. Requisiti Funzionali
- **RF1 — Modellazione Treno e Posti:** il treno è composto da carrozze e posti identificabili univocamente (es. `C1-1A`, `C1-1B`, ...).
- **RF2 — Prenotazione Parallela:** centinaia di utenti virtuali (eseguiti come `Task` concorrenti) tentano di prenotare posti in parallelo.
- **RF3 — Mutua Esclusione (Zero Double-Booking):** l'accesso al database/stato dei posti è sincronizzato in modo che nessun posto possa essere venduto due volte.
- **RF4 — Gestione Timeout (Hold → Confirm / Release):**
  - Quando un utente avvia la prenotazione di un posto libero, il posto viene bloccato temporaneamente (*hold*).
  - Se l'utente non conclude la conferma entro `X` secondi, la prenotazione viene annullata e il posto torna disponibile per altri utenti.
- **RF5 — Output Finale:**
  - Mappa visuale del treno con posti occupati e liberi.
  - Lista completa delle prenotazioni confermate (chi ha prenotato cosa).
  - Riepilogo statistico (tentativi, successi, rifiuti `"posto non disponibile"`, timeout scaduti).

## 3. Requisiti Non Funzionali & Invarianti
- **RNF1 — Correttezza sotto stress:** a fine simulazione deve valere `posti_occupati + posti_liberi == totale_posti`, e nessun posto può comparire assegnato a più utenti.
- **RNF2 — Efficienza della sincronizzazione:** le sezioni critiche devono proteggere solo le transizioni di stato in memoria, evitando di trattenere lock durante i tempi di attesa simulati.
- **RNF3 — Configurabilità:** numero di carrozze/posti, numero di utenti virtuali, timeout e strategia di sincronizzazione devono essere facilmente parametrizzabili per condurre esperimenti.
