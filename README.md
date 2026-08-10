# FO Manager ⚽

App web (PWA) per gestire la tua Società di fantacalcio manageriale: rosa, bilancio, mercato, statistiche, palmares e regolamento — tutto in un unico file, tutto offline, tutto tuo.

L'app parte **completamente vuota**: nessun dato precaricato, pronta per la tua Società. Al primo avvio trovi le istruzioni per iniziare direttamente nella schermata Rosa.

## Funzionalità

- **Rosa** — giocatori per reparto con badge ruolo, foto profilo, numero di maglia univoco (l'app blocca i duplicati), bandiera della nazionalità, tag di stato (Capitano, U21, Grigio, Comproprietà, Prestito, in rosa o fuori — con ingrigimento visivo per i giocatori "Grigio"), contatori dei limiti regolamentari con avvisi, divise della stagione. In elenco vedi il **valore attuale** di ciascun giocatore (bianco se invariato, verde se cresciuto, rosso se calato rispetto all'acquisto) — è puramente indicativo: per stipendio, budget e limiti di rosa conta sempre il valore di acquisto.
- **Scheda giocatore** — vista di dettaglio con ruolo, squadra, cartellino, stipendio e rate, maglia numerata caricabile (visibile solo qui) e statistiche suddivise per stagione; il tasto "Modifica" apre la scheda di modifica completa.
- **Bilancio** — feed dei movimenti, saldo e proiezioni a metà e fine stagione (verdi se positive, rosse se negative), dettaglio stipendi e rate per giocatore, clausole e bonus, calcolatore plus/minus con ammortamento per stagioni di permanenza, più tre calcolatori a scomparsa (si aprono e chiudono al tocco) per rimborso comproprietà obbligata, rimborso giocatore grigio in comproprietà e valore in rosa da un acquisto con contropartite miste.
- **Mercato** — lista provvisoria con proiezione del budget dopo gli acquisti, numero di giocatori in rosa con quanti grigi e quanti U21.
- **Stats** — classifica presenze/gol/assist ordinabile e filtrabile per ruolo, con vista "Totale" (somma di tutte le stagioni) oltre a quella per singola stagione, e modalità ⚡ per inserire P/G/A al volo (clic +1, clic destro −1).
- **Palmares** — piazzamenti stagione per stagione (Campione, Promosso, Ripescato, Retrocesso…) e bacheca trofei con foto.
- **Storico** — stagioni archiviate con registro operazioni, divise e note.
- **Regolamento** — articoli ricercabili, sempre a portata di tap.
- **Logo società** — visibile in ogni pagina e come watermark; PNG con trasparenza supportati.

## Aspetto

L'app ha due stili intercambiabili al volo, come un tema chiaro/scuro: **BetHub** (scuro, verde acqua, in stile con le altre app della stessa famiglia) e **Kickest** (chiaro, verde foresta + lime, titoli in un font display bold). Si cambia dalla pagina Altro → Aspetto; la scelta resta salvata sul dispositivo e non entra nel backup JSON della Società (è una preferenza di visualizzazione, non un dato della rosa). Al primo avvio l'app propone lo stile in base al tema chiaro/scuro del sistema.

## Come si usa

**In locale:** apri `index.html` in un browser moderno. Fine.

**Online (GitHub Pages):**
1. Carica questi file in un repository.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Apri l'URL che ti dà GitHub: da lì puoi anche **installarla** come app (Aggiungi a schermata Home / Installa app) e funziona offline grazie al service worker.

## Dati e backup

I dati vivono nel `localStorage` del browser (chiave `foManager_v1`), incluse le immagini (compresse in WebP/PNG al caricamento). Nessun server, nessun account.

- **Esporta backup** (pagina Altro) → scarica un JSON con *tutto*: rosa, movimenti, stagioni, foto, divise, logo e trofei.
- **Importa backup** → ripristina o sposta i dati su un altro dispositivo/browser.
- **`esempio_dati_FantaOrgoglio.json`** → un backup di esempio con una rosa completa già compilata, utile per vedere l'app "in azione" o come traccia da seguire: importalo da Altro → Importa backup.

⚠️ Il `localStorage` ha un limite di ~5–10 MB per sito: se carichi molte immagini ad alta risoluzione l'app ti avvisa al salvataggio. Esporta un backup ogni tanto.

## Struttura del progetto

```
index.html                          → l'app completa (HTML + CSS + JS in un solo file)
manifest.webmanifest                → manifest PWA
sw.js                                → service worker (cache-first, offline)
icons/                               → icone 192/512
esempio_dati_FantaOrgoglio.json      → backup di esempio, opzionale, da importare
```

## Note tecniche

- Nessuna dipendenza, nessuna build: un solo file HTML autosufficiente (font Inter da Google Fonts, con fallback di sistema).
- I colori dei mini-loghi delle squadre (Serie A/B/C) sono in una mappa interna, modificabile cercando `const TEAMS` in `index.html`.
- Regole di calcolo implementate: stipendio = 10% del valore (arrotondato per eccesso a 0,1), 1ª rata = metà per eccesso a passo 0,05, 2ª rata = metà per difetto a passo 0,1.
- Le statistiche sono etichettate per stagione (`stagione`): i dati importati da versioni precedenti dell'app, prive di questo campo, vengono automaticamente assegnati alla stagione 2025/26.
- Ogni giocatore ha un valore di acquisto (quello che conta per stipendio, budget e limiti di rosa) e un valore attuale, puramente indicativo, che non entra in nessun calcolo — serve solo per colpo d'occhio su come sta andando il cartellino (colorato in elenco: verde su, rosso giù). Importando dati di versioni precedenti, il valore attuale parte uguale a quello di acquisto.
- Le bandiere delle nazionalità sono SVG vettoriali fedeli (non emoji), adattate dal set open source [flag-icons](https://github.com/lipis/flag-icons) di lipis (licenza MIT); per restare leggero, il file semplifica lo stemma araldico delle 15 bandiere più elaborate (es. Messico, Spagna, Bolivia), mantenendo però colori, proporzioni e — dove è l'elemento che rende la bandiera riconoscibile, come lo scacchiere della Croazia — anche quel dettaglio.

## Licenza

[MIT](LICENSE)
