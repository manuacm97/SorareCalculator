# Calcolatore Sorare

Web app in un solo file HTML (PWA) per Sorare: inserisci il punteggio da raggiungere e il bonus carta di ogni giocatore. Puoi scrivere un punteggio base previsto per chi vuoi: gli altri giocatori si compilano da soli con lo stesso punteggio base, in modo da raggiungere il target. Dopo ogni partita inserisci il punteggio ufficiale e il resto si ricalcola.

- Più lineup salvate: crea, rinomina, duplica, riapri, modifica, elimina
- Salvataggio automatico su ogni modifica (localStorage del dispositivo)
- Backup JSON: esporta e importa per spostare le lineup tra PC e telefono
- Installabile sul telefono e funziona offline

## File

- `index.html` app completa
- `manifest.webmanifest`, `icon.svg`, `sw.js` per installazione e uso offline
- `.nojekyll` evita l'elaborazione Jekyll su GitHub Pages

## Pubblicazione su GitHub Pages

1. Su github.com crea un nuovo repository (es. `sorare-calc`), pubblico.
2. Carica tutti i file nella radice del repo (Add file, Upload files). Includi `.nojekyll`.
3. Vai in Settings, Pages. In "Build and deployment" scegli Source: Deploy from a branch, Branch: `main`, cartella `/ (root)`, poi Save.
4. Dopo circa un minuto l'app è su `https://TUO-UTENTE.github.io/sorare-calc/`.

Da terminale, in alternativa:

```bash
git init
git add .
git commit -m "Calcolatore Sorare"
git branch -M main
git remote add origin https://github.com/TUO-UTENTE/sorare-calc.git
git push -u origin main
```

## Uso sul telefono

Apri il link, poi dal menu del browser scegli "Aggiungi a schermata Home" (Safari) o "Installa app" (Chrome).

## Nota sui dati

Le lineup stanno nel browser del dispositivo in uso. Cancellare i dati del sito le elimina: usa "Esporta backup" ogni tanto. Il sito su GitHub Pages ha un indirizzo diverso da quello su claude.ai, quindi i due non condividono i dati.
