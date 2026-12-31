# DOOM-BOH

Note della patch 1.1

Il gioco era "doomlike", lo sparatutto in 3D dell'Esercizio 2 di Programmazione I (Lezione 4, Three.js). Adesso e' Doom-Boh: un FPS nelle Backrooms, con un elefante che scappa da Shrek, Germano Mosconi e Iginio Massari.

Il numero di versione ("Version 1.1") si legge in basso a sinistra nel menu principale: un clic apre le note della patch dentro il gioco.

Il gioco e' un solo file, `Doom-Boh.html`, con Three.js, i suoni e le immagini dentro. Per provarlo in locale: `python -m http.server` nella cartella `Giochi` e poi `http://localhost:8000/Doom-Boh.html`.

---

## Come si gioca

Sei un elefante finito per sbaglio nelle Backrooms. Devi sfuggire alla violenza distruttiva di Shrek, Germano Mosconi e Iginio Massari.

- Prendi tutte le chiavi (gialla, rossa e blu).
- Uccidi almeno il numero di nemici richiesto.
- Poi raggiungi la porta di uscita.
- Spara acqua con la proboscide.
- Ricarica fermo su una pozza blu.
- Il cibo (pane, mortadella, yogurt) ridà vita.
- Ogni morso toglie vita. Ti insegue un solo nemico alla volta.

| Tasto | Cosa fa |
|---|---|
| frecce, oppure W A S D | cammina e gira |
| mouse | gira a destra e a sinistra |
| SPAZIO, oppure clic | spara acqua con la proboscide |
| F | zanne (solo da vicino) |
| GIU' (o S) + Q | giro di 180 gradi |
| P | pausa |
| INVIO | conferma nei menu |
| ESC o CANC (Backspace) | torna indietro, o riprende dalla pausa |

---

## Novita' della patch 1.1

### Menu principale
- GIOCA, REGOLE, COMANDI, STATISTICHE, IMPOSTAZIONI, RICONOSCIMENTI ed ESCI (porta al sito).
- Stile Backrooms: pannello giallo scuro, voce scelta evidenziata, scritta che sfarfalla come un neon. Anche il logo sfarfalla.
- Sotto il logo non c'e' piu' niente oltre al menu (tolte le righe vecchie e "H: come si gioca").
- La telecamera gira in una zona libera del labirinto, lontana dai muri.
- Shrek, Mosconi e Massari si nascondono dietro i pilastri, ma si vedono. Succede solo nel menu: in partita nemici e posizioni non cambiano.
- Tutti i menu si usano con frecce, INVIO ed ESC, oppure con il mouse.
- Un riquadro INDIETRO piccolo in basso a destra, cliccabile. L'etichetta dice dove si torna: "TORNA AL MENU PRINCIPALE", "TORNA ALLA PAUSA" oppure "INDIETRO".
- Tre suoni sintetici: muoversi nel menu, confermare e tornare indietro.

### Difficolta'
- Dopo GIOCA si sceglie FACILE, NORMALE o DIFFICILE.
- Cambiano velocita', vita e danno dei nemici, la loro vista e le munizioni. Sotto le voci c'e' una descrizione.
- La scelta viene ricordata.

### Pausa
- P mette in pausa. Menu: RIPRENDI, RICOMINCIA, REGOLE, COMANDI, STATISTICHE, IMPOSTAZIONI, MENU PRINCIPALE. Senza logo.
- ESC riprende. Spariti il vecchio testo di pausa e i tasti R e M.

### Game over e vittoria
- Game over: RIGIOCA, DIFFICOLTA' (porta al menu difficolta', e da li si torna al game over) e MENU PRINCIPALE.
- Vittoria: "SEI RIUSCITO A SCAPPARE" con RIGIOCA e MENU PRINCIPALE.
- Mezzo secondo dopo la fine i tasti non scelgono niente, per non confermare per sbaglio mentre si spara.

### Pagine
- Sono grandi e centrate. Quando si aprono, dietro non si vedono il logo e il menu.
- REGOLE: la storia dell'elefante e le regole a puntini, una per riga, con i numeri veri del gioco.
- COMANDI: tabella dei tasti, con il mouse.
- STATISTICHE: tabella a righe alternate con partite, vittorie, sconfitte, nemici uccisi, record e tempo di gioco. Restano salvate nel browser.
- RICONOSCIMENTI: titoli di coda a scorrimento con il titolo fisso DOOM-BOH. Si chiudono da soli alla fine, o con clic, ESC o INVIO. Contenuto: Kyrus Productions, direzione, produzione, game design, programmazione, direzione artistica, cast, Three.js, ringraziamenti.
- NOTE DELLA PATCH: si apre con un clic su "Version 1.1" e ha la barra di scorrimento a tema.

### Impostazioni
- Due sottomenu: AUDIO e SCHERMO.
- AUDIO: una linea di regolazione per il volume degli effetti. Il volume parte al massimo. Si regola con sinistra e destra o con un clic sulla linea.
- SCHERMO: schermo intero e modalita' CRT (righe da vecchio monitor). Le scelte restano salvate.
- I suoni di voci, barriti e porta sono stati normalizzati: hanno tutti lo stesso livello percepito.

### HUD
- Nuovo HUD in stile action moderno e tondeggiante, senza riquadri.
- Etichette piccole con i due punti ("VITA:", "MUNIZIONI:", "CHIAVI:", "NEMICI:", "UCCISI:", "RECORD:") e numeri grandi.
- Barre sottili. I pallini delle chiavi hanno il colore della chiave.
- Con la vita sotto il 30% l'HUD diventa rosso e lampeggia. Con 5 munizioni o meno il numero diventa rosso.

### Controlli
- Il mouse fa girare lo sguardo a destra e a sinistra (il cursore viene catturato dal gioco).
- Se il mouse viene liberato, il gioco va in pausa.
- Il clic spara come prima.

### Font
- Tutti i testi usano il carattere Syne Mono, da Google Fonts. Serve internet: senza, si usa un carattere di sistema. Il logo in ASCII resta monospazio.

---

## Patch 1.0

Quello che e' cambiato rispetto al gioco di partenza (doomlike):

- Il gioco si chiama Doom-Boh ed e' ambientato nelle Backrooms: moquette gialla, corridoi e luce al neon.
- Il protagonista e' un elefante: spara acqua con la proboscide e usa le zanne da vicino.
- I bug in pixel diventano tre nemici con la foto: Germano Mosconi, Shrek e Iginio Massari, ognuno con le sue frasi.
- Una chiave sola diventa tre chiavi (gialla, rossa e blu). Bisogna anche uccidere un numero minimo di nemici.
- La porta di uscita e' quella di Minecraft.
- Il cibo (pane, mortadella, yogurt) ridà vita.
- Le pozze d'acqua ricaricano i colpi, fino alla loro capacita'.
- Barriti d'elefante e voci dei nemici. Tutti i suoni e le immagini sono dentro il file.
- Una schermata "Come si gioca" prima di cominciare.

---

## Come ho ricavato queste note

- La 1.0 viene dalla cronologia git (commit `d5e6632`) e dal confronto con `doomlike.html`.
- La 1.1 non e' ancora in git: viene dalle modifiche fatte al file nelle ultime sessioni.
- Quello che e' stato provato solo in Chrome senza finestra (con eventi simulati): menu, pagine, HUD, difficolta', game over e vittoria, personaggi nascosti nel menu. Non provati con mouse, tastiera, audio e schermo intero veri: la cattura del mouse, il volume reale e la fine dei titoli di coda.
