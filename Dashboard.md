# Dashboard

La dashboard e' la pagina principale che mostra una panoramica in tempo reale del server Pi-hole selezionato.

## Barra di Stato
In alto mostra:
- **Indicatore** (pallino colorato): verde = attivo, giallo = disabilitato, grigio = disconnesso
- **Stato**: "Pi-hole Attivo" o "Pi-hole Disabilitato"
- **Versione**: Core, Web e FTL del server

## Stat Cards (prima riga)
| Card | Descrizione | Colore |
|------|-------------|--------|
| **Query Totali** | Numero totale di query DNS oggi | Azzurro |
| **Query Bloccate** | Query bloccate da gravity/regex/denylist | Rosso |
| **% Blocco** | Percentuale di query bloccate | Giallo |
| **Domini Blocklist** | Numero totale di domini nelle liste di blocco | Viola |

## Stat Cards (seconda riga)
| Card | Descrizione | Colore |
|------|-------------|--------|
| **Client Attivi** | Numero di dispositivi che hanno fatto query | Teal |
| **Domini Unici** | Numero di domini diversi richiesti | Arancione |
| **Inoltrate** | Query inviate ai DNS upstream | Blu |
| **In Cache** | Query risposte dalla cache DNS (veloce) | Verde |

## Grafico Query 24 Ore
Grafico a barre che mostra le query totali (blu) e bloccate (rosso) nelle ultime 24 ore, con intervalli di 10 minuti. L'asse X mostra le ore, l'asse Y il numero di query.

## Auto-refresh
La dashboard si aggiorna automaticamente in base all'intervallo configurato nelle impostazioni (default: ogni 5 secondi).
