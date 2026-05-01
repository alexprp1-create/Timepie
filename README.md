# TimePie - 24h della tua giornata

PWA (Progressive Web App) installabile su Android. Una torta di 24 fette per registrare come spendi le tue ore e confrontarle con la giornata ideale che vorresti vivere.

## Struttura del pacchetto

```
timepie/
├── index.html      # Tutta la app (UI, logica, SVG pie)
├── manifest.json   # Metadati PWA per installazione
├── sw.js           # Service worker (funziona offline)
├── icon.svg        # Icona vettoriale
├── icon-192.png    # Icona Android (home screen)
├── icon-512.png    # Icona Android (splash screen)
└── README.md
```

## Come installare sul telefono

Una PWA si installa servendola da un URL HTTPS. Hai 3 opzioni, dalla più semplice alla più "tua":

### Opzione 1 — GitHub Pages (gratis, 5 minuti)

1. Crea un repo su GitHub (es. `timepie`)
2. Carica tutti i file (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`)
3. Vai in `Settings → Pages`, sorgente `main` branch, root `/`
4. GitHub ti dà un URL tipo `https://tuonome.github.io/timepie/`
5. Apri quell'URL su Chrome del telefono → menù `⋮` → `Aggiungi a schermata Home` (oppure clicca l'icona 📲 in alto a destra nell'app stessa)

### Opzione 2 — Netlify Drop (ancora più veloce, anche senza account)

1. Vai su https://app.netlify.com/drop
2. Trascina la cartella `timepie/` nella finestra
3. Ti dà un URL tipo `https://random-name.netlify.app`
4. Apri su Chrome Android e installa come sopra

### Opzione 3 — Server locale per provarla subito sul PC

```bash
cd timepie
python3 -m http.server 8000
# poi apri http://localhost:8000 nel browser
```

Per provarla dal telefono nella stessa rete del PC: trova l'IP locale del PC (`ip a` su Linux, `ipconfig` su Windows) e apri `http://192.168.x.x:8000` dal telefono. Nota: per l'installazione completa come PWA serve HTTPS (eccetto localhost), quindi le opzioni 1 e 2 sono migliori per l'uso quotidiano.

## Come si usa

- **Oggi**: torta a 24 fette (le ore 0-23). Tocca una o più fette, poi tocca una categoria per assegnarla. Le frecce ‹ › navigano tra i giorni.
- **Modalità Reale vs Ideale**: il toggle in alto. In "Ideale" imposti come *vorresti* fosse una giornata feriale e una weekend (vengono salvate separatamente).
- **Confronto**: vedi differenze tra ideale e reale per oggi, settimana, weekend, feriali, mese.
- **Aggregati**: torta media e statistiche su settimana/weekend/feriali/mese/tutto lo storico.
- **Impostazioni**: aggiungi/modifica/elimina categorie, esporta JSON o CSV, importa, reset.

## Dati

Tutto è salvato in **IndexedDB** sul telefono (privacy totale, nessun cloud). Esporta JSON per backup, CSV per analisi in Excel/Python.

## Categorie default

Dormire, Lavoro, Famiglia, Affetti, Sport, Hobby, Riposo, Pasti, Spostamenti, Tempo libero, Studio, Niente. Tutte modificabili.
