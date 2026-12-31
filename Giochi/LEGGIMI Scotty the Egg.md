# SCOTTY THE EGG

Note della patch 1.1

Il gioco era Neon Dodge, l'Esercizio 1 di Programmazione I (Lezione 4, Three.js), e adesso e' Scotty the Egg: un uovo con un chicco di riso nel corpo che corre su una pista-chitarra e scappa dai piatti di riso con l'uovo.

Il numero di versione ("Version 1.1") si legge in basso a sinistra nel menu principale: un clic apre le note della patch dentro il gioco.

---

## Come si gioca

Sei Scotty, un uovo a cui alla nascita e' stato impiantato un chicco di riso nel corpo. Devi sfuggire ai piatti di riso con l'uovo che ti danno la caccia e raccogliere il riso Scotti: ti serve per sopravvivere.

- I PIATTI vanno schivati: ogni colpo toglie una vita (si parte con 10).
- I PACCHI DI RISO danno +50 punti. Se sono in aria, si prendono saltando.
- Il pacco ORO da il god mode per 6 secondi: i piatti non fanno niente.
- La velocita' aumenta sempre: piu' vai lontano, piu' punti fai.
- Passando sulle linee del ponte suona lo strumento scelto.
- A 7777 punti Scotty entra nel portale: finale e THE END.
- Finite le vite, sei stato strapazzato: batti il record!

| Tasto | Cosa fa |
|---|---|
| frecce sinistra e destra, oppure A e D | si sposta |
| SPAZIO | salta |
| P | pausa |
| C | comandi (da menu e pausa) |
| I | impostazioni (da menu e pausa) |
| R | ricomincia (dalla pausa e dal game over) |
| M | menu principale (dalla pausa e dal game over) |
| INVIO o SPAZIO | conferma nei menu |
| CANC (Backspace) | torna indietro nei menu |
| mouse | sceglie e conferma in tutti i menu |

---

## Novita' della patch 1.1

### Menu
- Il menu principale: GIOCA, REGOLE, COMANDI, STATISTICHE, IMPOSTAZIONI, RICONOSCIMENTI, ESCI. ESCI riporta al sito con l'elenco dei giochi.
- GIOCA apre il menu DIFFICOLTA'; scegliere un livello fa partire la partita.
- Tutti i menu si usano anche con il mouse: passandoci sopra si sceglie la voce, il clic conferma.
- Il riquadro dei menu ha sempre la stessa larghezza, qualunque cosa ci sia scritta.
- Tema uovo e riso: guscio crema con chicchi sullo sfondo, bordo giallo tuorlo, voce scelta a forma di tuorlo.
- Il tasto INDIETRO e' una ciotolina che dice sempre dove si torna: alla pausa, al game over o al menu principale.
- Font Baloo 2 da Google Fonts (serve internet: senza, il gioco usa il carattere di sistema). Il logo e i messaggi di errore restano in monospace.
- In basso a sinistra, nel menu principale, c'e' "Version 1.1": e' cliccabile e apre la pagina NOTE DELLA PATCH (si scorre con rotella, frecce o W e S; si esce con il tasto in basso o con CANC).

### Pausa e game over
- Menu di pausa: RIPRENDI, RICOMINCIA, REGOLE, COMANDI, STATISTICHE, IMPOSTAZIONI, MENU PRINCIPALE.
- Menu di game over: RIGIOCA, DIFFICOLTA', STATISTICHE, MENU PRINCIPALE. Punti e record non sono piu' nel menu.
- DIFFICOLTA' e' un menu a parte, senza logo: se si apre dal game over, INDIETRO riporta al game over.

### Guida e statistiche
- REGOLE: pagina grande con la storia di Scotty e l'elenco delle regole a puntini (il puntino e' un tuorlo).
- COMANDI: pagina dedicata, con la scorciatoia C.
- STATISTICHE: tabella con partite, punti totali, riso raccolto, tempo di gioco e altro.
- Se il testo non sta nel riquadro, si rimpicciolisce da solo.

### Impostazioni
- Divise in tre sezioni: AUDIO, SCHERMO, GIOCO, ognuna con il suo INDIETRO.
- AUDIO: il volume degli EFFETTI e quello della MUSICA sono separati, piu' lo STRUMENTO. Il volume e' una linea con un pallino, niente numeri; si puo' cliccare sulla linea. Cambiandolo si sente una nota di prova.
- SCHERMO: schermo intero.
- GIOCO: unita' della velocita' (km/h o mph).
- L'impostazione SUONI e' stata tolta dal menu: basta mettere i volumi a zero.

### Riconoscimenti
- Il titolo SCOTTY THE EGG resta fermo in cima, i nomi scorrono sotto senza strisce.
- Le ultime due frasi sono piu' piccole del titolo.
- Il tasto TORNA AL MENU PRINCIPALE c'e' sempre, anche dopo THE END. Un clic chiude i titoli.

---

## Patch 1.0: dal modello alla prima versione

Controllata con la cronologia di git (commit `8deb35d`, `d540ac1`, `2ce029b`, `267e513`) e con il file di partenza neon-dodge.html.

### Dal modello Neon Dodge
- La navicella diventa Scotty, un uovo con un chicco di riso; i cubi diventano piatti di riso con l'uovo.
- Pista-chitarra: fondo di legno scuro, tasti d'argento, bordi crema; mare, lampioni, pilastri e un ciclo di giorno di 300 secondi.
- Partenza con 10 vite e velocita' piu' bassa (10 m/s, +0.3 al secondo).
- Il titolo del file passa da NEON DODGE a Scotty the Egg.

### Novita' di gioco
- Salto con SPAZIO (forza e gravita' regolabili).
- Pacchi di riso (+50 punti) a terra e sospesi; pacco Oro con god mode di 6 secondi.
- Le corde del ponte suonano lo strumento scelto, con note registrate vere (pianoforte, chitarra, flauto, trombone, violino, basso) e versioni sintetiche.
- Piu' telecamere.

### Finale e suoni
- A 7777 punti Scotty entra nel portale: una spirale lo risucchia e il gioco finisce con THE END.
- Titoli di coda con tutti i nomi; poi si torna al menu principale.
- Logo a uova e riso nel menu principale.
- Suoni nuovi per salto, colpo, traguardo, partenza e menu. Il suono di fine partita e' dentro il file, cosi' si sente anche online.

---

## Per chi vuole modificarlo

- E' un solo file: `Scotty the Egg.html` (Three.js e' incluso, niente installazioni).
- Per le note della patch: aggiungere un blocco in cima a `NOTE_PATCH` e cambiare `VERSIONE`.
- Il font si cambia con la variabile `FONT` e il link nell'`<head>`.
- Provato solo in Chrome senza finestra, con eventi simulati: mouse vero, audio, schermo intero e una partita completa non sono stati provati.
