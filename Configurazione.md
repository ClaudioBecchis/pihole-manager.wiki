# Configurazione

## Primo Avvio
Al primo avvio si apre automaticamente il dialog di configurazione con due tab (Server 1 e Server 2).

### Campi da compilare per ogni server

| Campo | Descrizione | Esempio |
|-------|-------------|---------|
| **Nome Server** | Nome identificativo | Pi-hole Primary |
| **Host / IP** | Indirizzo IP del Pi-hole | 192.168.10.100 |
| **Porta** | Porta HTTP | 80 |
| **Password** | Password Pi-hole (opzionale) | (vuota se non impostata) |

### Intervalli di Refresh
- **Refresh dashboard**: ogni quanti secondi aggiornare le statistiche (default: 5)
- **Refresh query log**: ogni quanti secondi aggiornare il log query (default: 3)

### Test Connessione
Prima di salvare, usa il pulsante **Test Connessione** per verificare che l'app riesca a comunicare con il server Pi-hole. Mostra la versione di Pi-hole se la connessione ha successo.

## Modificare le Impostazioni
Dopo il primo avvio, le impostazioni sono sempre accessibili dal pulsante **Impostazioni** in fondo alla sidebar.

## File di Configurazione
Le impostazioni vengono salvate in `config.json` nella stessa cartella dell'applicazione:

```json
{
  "servers": [
    {
      "name": "Pi-hole Primary",
      "host": "192.168.10.100",
      "port": 80,
      "password": "",
      "use_https": false
    },
    {
      "name": "Pi-hole Secondary",
      "host": "192.168.10.111",
      "port": 80,
      "password": "",
      "use_https": false
    }
  ],
  "refresh_interval": 5,
  "query_log_refresh": 3,
  "theme": "default-darker"
}
```

## Server senza Password
Pi-hole v6 funziona anche senza password. Se non hai impostato una password nella dashboard Pi-hole, lascia il campo password vuoto.
