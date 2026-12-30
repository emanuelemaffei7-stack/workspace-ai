# PINGU PONG

Note della patch · Version 1.2

Pong in Phaser, rifatto a tema pinguini: Pingu contro Pinga, su un campo innevato visto dall'alto.
Il gioco parte da `Giochi/Pingu Pong.html` e si apre con un doppio clic in Chrome. Niente server, niente installazioni.

---

## Come si gioca

Se la palla supera una racchetta, il punto va all'avversario.
Il primo che arriva a **3 punti** vince.
A ogni colpo la palla diventa più veloce. Dopo **20 secondi** di ogni round arriva una seconda palla (la faccia di Pinga).
Più colpisci la palla vicino al bordo della racchetta, più parte storta.

| Giocatore | Racchetta | Tasti |
|---|---|---|
| **Giocatore 1, Pingu** | sinistra (rossa) | W / S |
| **Giocatore 2, Pinga** | destra (arancione) | frecce su / giù |

Contro il computer, Pinga è il computer. Pingu può usare W / S oppure le frecce.

### Gli altri tasti

| Tasto | Cosa fa |
|---|---|
| W / S o frecce | ti sposti tra le voci dei menu |
| Frecce sinistra / destra | nelle Impostazioni, Audio: abbassano o alzano il volume |
| INVIO o SPAZIO | confermi la voce scelta |
| BACKSPACE | torni indietro (anche dal menu di fine partita) |
| 1 e 2 | nel menu "Gioca", scorciatoie: 1 = contro il computer, 2 = due giocatori |
| P | pausa, e riprendi dalla pausa |
| T | mostra o nasconde i rettangoli della fisica |

---

## Novità

### Menu
- **Nuovo menu principale** con sei voci: **Gioca, Regole, Comandi, Impostazioni, Riconoscimenti, Esci**.
- **Gioca** apre due voci selezionabili: **1vsCPU** e **1vs1**. Solo dopo **1vsCPU** compare la scelta della difficoltà: **Facile** (racchetta del computer al 50% della velocità, mira che sbaglia spesso), **Normale** (i valori di `DIFFICOLTA` e `ERRORE_COMPUTER`: 70% e errore 80) e **Difficile** (90% e errore 45: non sbaglia più la mira, lo batti con i tiri storti e la palla che accelera). Con 1vs1 si parte subito.
- **Regole**: una pagina con un punto per ogni regola. I numeri (punti per vincere, secondi della seconda palla) si leggono dalle impostazioni.
- **Comandi**: una pagina con l'elenco dei tasti, scritta con Pingu e Pinga.
- **Esci** riporta al sito (la pagina `Sito Hub/Kyrus.html`) dopo mezzo secondo, il tempo del suono.
- **Nuovo menu di pausa** (tasto P): **Riprendi, Ricomincia, Regole, Comandi, Impostazioni, Menu principale**. P e BACKSPACE riprendono subito; Ricomincia riparte da 0 - 0 con la stessa modalità. Regole e Comandi, aperti dalla pausa, tornano alla pausa.
- **Nuovo menu di fine partita**: titolo "Vince Pingu!" o "Vince Pinga!", poi **Rivincita** (stessa modalità, punti a zero), **Cambia difficoltà** (solo contro il computer, riporta alla scelta Facile / Normale / Difficile) e **Menu principale**. Per mezzo secondo i tasti vengono ignorati, così un tasto premuto giocando non sceglie una voce per sbaglio.
- **Impostazioni** (anche dalla pausa), con due sottomenu: **Audio**, con due selettori da 0 a 10 per gli **effetti** e per la **musica** (si cambiano con le frecce sinistra/destra), e **Schermo**, con lo schermo intero sì/no e **Mostra fisica** sì/no (come il tasto T: mostra i rettangoli che la fisica usa per le collisioni). I volumi restano salvati nel browser. Backspace torna indietro.
- **Riconoscimenti**: titoli di coda dentro il riquadro, che scorrono dal basso verso l'alto, con il nome del gioco in alto: Kyrus Productions, direzione, produzione, game design, programmazione, Pong (Atari, 1972), Phaser e supporto morale (Marialucia Briamonte, Mattia Esposito, Francesco Di Zenzo). Scorrono piano, per leggere con calma. Backspace per tornare.
- **Mouse nei menu**: il cursore sceglie la voce (menu principale, Gioca, pausa, fine partita, Impostazioni) e il clic sinistro la conferma. Nell'Audio Effetti e Musica hanno una striscia che si riempie in base al volume (da 0 a 10). Un clic nella metà sinistra della riga abbassa il volume, uno nella metà destra lo alza. Il pulsante in basso a destra si può cliccare.
- **Il cursore resta sulla voce** da cui si torna indietro: se apri Regole e torni al menu, il cursore è ancora su Regole, non sulla prima voce. Vale per tutti i menu.
- **Version 1.2** in basso a sinistra nel menu principale: passandoci sopra col mouse si illumina, il clic apre le **Patch notes**, con tutte le versioni (1.2, 1.1, 1.0) una sotto l'altra in un riquadro che scorre. Si scorre con la rotella, trascinando col mouse o con W / S e le frecce; Backspace o il pulsante in basso tornano al menu. Il numero si cambia con `VERSIONE`, il testo sta nella lista `PATCH`.
- La voce scelta ha ai lati la faccia di Pingu (a sinistra) e quella di Pinga (a destra).
- In basso a destra, nei menu, c'è il pulsante con la sua cornice: **Torna al menu principale** (o **Torna alla pausa** se si arriva dalla pausa, o **Indietro** dentro Audio e Schermo). Si clicca col mouse (passandoci sopra si illumina e si ingrandisce un po'); Backspace fa la stessa cosa.
- Il logo e il menu sono più in alto. Il menu di pausa e le pagine Regole e Comandi, aperte dalla pausa, sono più in basso, sotto il tabellone dei punti.
- Il **tabellone dei punti** ha lo stesso riquadro dei menu, in miniatura.

### Aspetto
- **Riquadri a tema pinguino** per tutti i menu: bordo blu notte, linea azzurro ghiaccio dentro, quattro palline di neve negli angoli e angoli tondi.
- **Sfondo del menu**: colline azzurrine, neve, **tre igloo** (cupola con il lato destro in ombra, mattoni, tunnel d'ingresso con la porta scura, base che sfuma nella neve) e **40 fiocchi di neve** che cadono.
- **Campo da gioco innevato visto dall'alto**: neve bianca con cumuli, grana e due mucchi di neve ai bordi in alto e in basso. Nel menu il campo non si vede.

### Suoni e musica
- Il "noot noot" quando la palla colpisce una racchetta e il suono della vittoria sono rimasti come prima.
- **Suoni rifatti**: la palla sul muro (un "toc" basso) e il punto (quattro note che scendono).
- **Suoni nuovi**: spostarsi nei menu, confermare, tornare indietro, inizio partita, lancio della palla, arrivo della seconda palla, pausa, ripresa, uscita.
- **Musica di sottofondo invernale**, un loop di 8 battute generato dal codice: una melodia da carillon, un basso che dondola come un pinguino e campanellini da slitta. Il volume è normale nei menu, la metà in partita e quasi muto a fine partita. Parte quando premi il primo tasto, perché il browser accende l'audio solo allora.

### Il computer
- Il computer ora **sbaglia la mira**: a ogni tuo colpo tira a sorte di quanti pixel sbaglia e insegue il punto sbagliato (`ERRORE_COMPUTER`).
- **Più facile**: `DIFFICOLTA` da 10 a 7, `ERRORE_COMPUTER` a 80.
- La palla è **più lenta all'inizio**: `VELOCITA_PALLA` da 500 a 350.

### Strumenti
- Il tasto **T** mostra o nasconde i rettangoli della fisica mentre giochi.

---

## Nuove impostazioni (in cima al file)

| Nome | Cosa fa |
|---|---|
| `ERRORE_COMPUTER` | quanto può sbagliare la mira il computer, in pixel (0 = mai) |
| `COLORE_MENU_BORDO`, `COLORE_MENU_GHIACCIO` | i colori dei riquadri dei menu |
| `PAGINA_SITO` | dove porta "Esci" |
| `VERSIONE` | il numero scritto in basso a sinistra nel menu principale |
| `PATCH` | le patch notes: una voce per versione, con la lista delle novità |
| `SUONO_MENU_SPOSTA`, `SUONO_MENU_CONFERMA`, `SUONO_INDIETRO`, `SUONO_INIZIO`, `SUONO_SERVIZIO`, `SUONO_SECONDA_PALLA`, `SUONO_PAUSA`, `SUONO_RIPRENDI`, `SUONO_ESCI` | le note dei suoni nuovi |
| `MUSICA_ATTIVA`, `VOLUME_MUSICA`, `BPM_MUSICA` | musica accesa o spenta, volume e velocità |

---

## Correzioni

- Nel vecchio menu la scritta "1vs1" avviava la partita contro il computer. Ora le etichette sono giuste: **1vsCPU** è contro il computer, **1vs1** è a due giocatori.
- In `muoviComputer` c'era una riga doppia che cancellava l'errore di mira: il computer non sbagliava mai. Tolta.
- Con la fisica accesa (T), si vedeva il quadratino della seconda palla anche prima che arrivasse. Ora i rettangoli si vedono solo per gli oggetti che sono davvero in scena.
- Il campo (rete e racchette) non si vede più nel menu.

---

## Provato e tolto

- **Ostacolo in mezzo al campo**: provato, non piaceva, rimosso.
- **Sfondo nero trasparente nella pausa**: provato, rimosso.
- **Impronte di pinguino sul campo**: provate, rimosse.
- **Mucchi di neve attorno agli igloo**: provati, troppo invadenti. Al loro posto la base degli igloo sfuma nella neve.

---

## Note

- I suoni, e la musica, sono note generate dal codice (onde a 8 bit): non ci sono file audio, tranne il "noot noot" e la musica della vittoria, scritti come testo dentro il file.
- Le facce di Pingu e Pinga sono immagini scritte come testo dentro il file, usate sia per le palle sia nei menu.
- "Esci" riporta al sito. Un gioco aperto in una scheda non può chiudere la scheda da solo.
