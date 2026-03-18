# Build da Sorgente

## Requisiti
- Node.js 18+ (consigliato 20+)
- npm 9+
- Git

## Clonare il Repository
```bash
git clone https://github.com/ClaudioBecchis/pihole-manager.git
cd pihole-manager
```

## Installare Dipendenze
```bash
npm install
```

## Avviare in Modalita Sviluppo
```bash
npm start
```

## Compilare l'Eseguibile
```bash
npm run build
```

L'eseguibile viene generato in `dist/PiHole Manager 1.0.0.exe` come file portatile (non richiede installazione).

## Struttura File Sorgente
```
src/
  main.js         - Processo principale Electron (finestra, IPC, config)
  preload.js      - Bridge sicuro tra main e renderer
  pihole-api.js   - Client API Pi-hole v6 (classe PiHoleAPI con fetch)
  index.html      - Interfaccia completa (HTML + CSS con 6 temi)
  renderer.js     - Logica UI (navigazione, polling, rendering, azioni)
```

## Personalizzare i Temi
I temi sono definiti come variabili CSS in `src/index.html` nella sezione `<style>`. Ogni tema e' una classe CSS (es. `.theme-default-darker`) che sovrascrive le variabili CSS di `:root`.

Per aggiungere un tema personalizzato:
1. Crea una nuova classe `.theme-mio-tema` con le variabili CSS
2. Aggiungi un `<option>` nel select `#themeSelect`
3. Ricompila
