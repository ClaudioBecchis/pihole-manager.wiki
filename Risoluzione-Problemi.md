# Risoluzione Problemi

## L'app non si connette al Pi-hole
- Verifica che l'IP del Pi-hole sia raggiungibile dalla tua rete
- Verifica che la porta sia corretta (default: 80)
- Prova ad aprire `http://IP_PIHOLE/api/stats/summary` nel browser
- Se il Pi-hole ha una password, inseriscila nelle impostazioni

## I dati non si aggiornano
- Controlla la connessione di rete
- Prova a premere F5 o a cambiare pagina e tornare
- Verifica che Pi-hole sia attivo e l'API funzioni

## L'app si blocca o e' lenta
- Aumenta l'intervallo di refresh nelle impostazioni (es. 10 secondi)
- Se hai molte query, il rendering della tabella potrebbe essere lento con refresh a 1 secondo

## Gravity update non mostra progressi
- Il gravity update puo' richiedere diversi minuti
- Il polling controlla lo stato ogni 5 secondi
- Se va in timeout (5 minuti), l'aggiornamento potrebbe essere ancora in corso sul server

## Errore "Cannot connect" o simili
- Pi-hole v5 NON e' supportato. Serve Pi-hole v6.x
- L'API v6 e' su `/api/`, non su `/admin/api.php`

## Il .exe viene bloccato da Windows Defender
- Il .exe non e' firmato digitalmente (non ha code signing)
- Clicca "Ulteriori informazioni" > "Esegui comunque"
- In alternativa, aggiungi un'eccezione in Windows Defender

## Come resettare la configurazione
Cancella il file `config.json` nella stessa cartella dell'eseguibile. Al prossimo avvio si aprira' il dialog di configurazione.
