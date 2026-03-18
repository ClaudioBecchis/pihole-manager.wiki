# Impostazioni Avanzate

La sezione Avanzate e' accessibile dalla sidebar cliccando su **Avanzate**. Contiene 4 pagine.

## Adlists (Blocklist)
Gestione delle liste di blocco sottoscritte.

- **Aggiungi lista**: Inserisci l'URL e scegli il tipo (block/allow)
- **Tabella liste**: Mostra tutte le liste con:
  - Toggle on/off per attivare/disattivare
  - Tipo (block/allow)
  - URL della lista
  - Numero di domini
  - Stato (OK/N/A/Errore)
  - Pulsante Elimina
- **Conteggio**: Numero totale liste e domini attivi

Dopo aver aggiunto o rimosso liste, esegui un **Gravity Update** dalla pagina Gestione per applicare le modifiche.

## DNS & Record
Configurazione completa del DNS.

### Server DNS Upstream
Modifica i server DNS a cui Pi-hole inoltra le query. Un server per riga.
Esempio:
```
1.1.1.3
1.0.0.3
127.0.0.1#5335
```

### Opzioni DNS
Toggle per le opzioni avanzate:
- **DNSSEC** - Validazione risposte DNS
- **Domain Needed** - Non inoltrare query senza dominio
- **Bogus Private** - Non inoltrare reverse lookup per IP privati
- **Query Logging** - Registra tutte le query
- **EDNS0 ECS** - Invia info sottorete al DNS upstream
- **Block ESNI** - Blocca Encrypted SNI

### Record DNS Locali (Hosts)
Aggiungi record DNS personalizzati (IP -> Dominio) per risolvere nomi locali.

### Record CNAME
Aggiungi alias CNAME (Sorgente -> Destinazione).

## Sistema
- **Gruppi**: Gestione dei gruppi Pi-hole (aggiungi/rimuovi)
- **Manutenzione**: Gravity update, restart DNS, flush log
- **Log avanzato**: Log delle azioni eseguite

## Log Pi-hole
Log completo del server DNS con filtri:
- **Tutto**: Tutte le righe del log
- **Solo bloccati**: Solo query bloccate da gravity/regex/denylist
- **Solo errori**: SERVFAIL, REFUSED, timeout, NXDOMAIN
- **Solo inoltrati**: Query inviate ai DNS upstream

Include ricerca testuale e colori per tipo di riga.
