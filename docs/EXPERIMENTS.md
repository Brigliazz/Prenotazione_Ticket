# Esperimenti e Benchmark — TrainBooking

Questo documento raccoglierà i risultati sperimentali confrontando le diverse strategie di sincronizzazione e i parametri di carico.

## Scenari pianificati
1. **Baseline (Lock Globale):** singolo lock sull'intero database dei posti.
2. **Ottimizzazione (Lock Granulare per Posto):** mutua esclusione per singolo posto (con `ConcurrentDictionary` + lock dedicato).
3. **Stress Test Timeout:** variazione della percentuale di utenti che sforano il timeout e verifica del recupero/riassegnazione dei posti liberati.

## Metriche da registrare
- Tempo totale di esecuzione (ms)
- Throughput (tentativi/sec)
- Conteggio prenotazioni confermate, `"posto non disponibile"`, timeout scaduti
- Esito audit invarianti (0 double-booking)

*(Da compilare dopo l'implementazione della Fase 4 e Fase 5.)*
