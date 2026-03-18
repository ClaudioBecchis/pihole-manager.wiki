# Query Log

Il Query Log mostra le ultime 200 query DNS in tempo reale con aggiornamento automatico.

## Filtri
- **Cerca**: filtra per dominio o nome/IP client
- **Stato**: Tutti, Permesse, Bloccate
- **Tipo**: Tutti, A, AAAA, HTTPS, PTR, SRV

## Colonne
| Colonna | Descrizione |
|---------|-------------|
| **Ora** | Timestamp della query (HH:MM:SS) |
| **Tipo** | Tipo di record DNS (A, AAAA, HTTPS, PTR, ecc.) |
| **Dominio** | Dominio richiesto |
| **Client** | Nome o IP del dispositivo che ha fatto la query |
| **Stato** | Badge verde "OK" o rosso "Bloccato" |

## Colori
- **Verde**: query permesse (forwarded, cache, retried)
- **Rosso**: query bloccate (gravity, regex, denylist, external)

## Conteggio
In alto a destra viene mostrato il numero di query visibili dopo i filtri.

## Auto-refresh
Il log si aggiorna automaticamente in base all'intervallo configurato (default: ogni 3 secondi).
