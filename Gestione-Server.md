# Gestione Server

La pagina Gestione permette di controllare il blocco Pi-hole, gestire le liste allow/deny, e eseguire operazioni di manutenzione.

## Controllo Blocco
- **ABILITA BLOCCO**: Riattiva il filtraggio DNS (pulsante verde)
- **DISABILITA BLOCCO**: Disattiva il filtraggio permanentemente (pulsante rosso)
- **Disabilita temporaneo**: Scegli durata (secondi/minuti/ore) e clicca Disabilita

Ogni azione richiede conferma.

## Allow List (Whitelist)
Domini che non vengono mai bloccati, anche se presenti nelle blocklist.
- Inserisci il dominio nel campo e clicca **Aggiungi**
- Clicca **X** per rimuovere un dominio dalla lista

## Deny List (Blacklist)
Domini bloccati manualmente, indipendentemente dalle blocklist.
- Inserisci il dominio nel campo e clicca **Aggiungi**
- Clicca **X** per rimuovere un dominio dalla lista

## Aggiornamento Liste (Gravity)
Il pulsante **Aggiorna Liste** avvia un gravity update che:
1. Scarica tutte le blocklist configurate
2. Ricompila il database gravity
3. Mostra una **progress bar** e un **log dettagliato** con:
   - Numero liste attive
   - Stato di avanzamento (polling ogni 5 secondi)
   - Conteggio domini finale
   - Timestamp ultimo aggiornamento

## Altre Azioni
- **Riavvia DNS**: Riavvia il resolver DNS di Pi-hole
- **Flush Log**: Cancella tutti i log delle query (irreversibile)

## Log Azioni
In fondo alla pagina, il log azioni mostra tutte le operazioni eseguite con timestamp.
