# Installazione

## Requisiti
- Windows 10 o 11 (64-bit)
- Pi-hole v6.x in esecuzione sulla rete locale
- Connessione di rete verso il/i server Pi-hole

## Eseguibile Portatile (consigliato)
1. Vai alla pagina [Releases](https://github.com/ClaudioBecchis/pihole-manager/releases)
2. Scarica `PiHole.Manager.1.0.0.exe`
3. Copialo dove preferisci (Desktop, cartella dedicata, ecc.)
4. Lancialo con doppio click

Non richiede installazione. Il file `config.json` viene creato nella stessa cartella dell'eseguibile al primo avvio.

## Da Sorgente
```bash
git clone https://github.com/ClaudioBecchis/pihole-manager.git
cd pihole-manager
npm install
npm start
```

Richiede Node.js 18+ installato.
