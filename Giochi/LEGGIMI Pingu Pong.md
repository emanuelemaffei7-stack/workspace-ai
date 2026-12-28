# PINGU PONG

Note della patch · 28 dicembre 2026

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
| INVIO | confermi la voce scelta |
| BACKSPACE | torni indietro (anche dal menu di fine partita) |
| 1 e 2 | nel menu "Gioca", scorciatoie: 1 = contro il computer, 2 = due giocatori |
| P | pausa, e riprendi dalla pausa |
| T | mostra o nasconde i rettangoli della fisica |

---

## Novità

### Menu
- **Nuovo menu principale** con quattro voci: **Gioca, Regole, Comandi, Esci**.
- **Gioca** apre due voci selezionabili: **1vsCPU** e **1vs1**.
- **Regole**: una pagina con un punto per ogni regola. I numeri (punti per vincere, secondi della seconda palla) si leggono dalle impostazioni.
- **Comandi**: una pagina con l'elenco dei tasti, scritta con Pingu e Pinga.
- **Esci** riporta al sito (la pagina `Sito Hub/Kyrus.html`) dopo mezzo secondo, il tempo del suono.
- **Nuovo menu di pausa** (tasto P): **Riprendi, Regole, Comandi, Menu principale**. P e BACKSPACE riprendono subito. Regole e Comandi, aperti dalla pausa, tornano alla pausa.
- **Nuovo menu di fine partita**: titolo "Vince Pingu!" o "Vince Pinga!", poi **Rivincita** (stessa modalità, punti a zero) e **Menu principale**. Per mezzo secondo i tasti vengono ignorati, così un tasto premuto giocando non sceglie una voce per sbaglio.
- La voce scelta ha ai lati la faccia di Pingu (a sinistra) e quella di Pinga (a destra).
- In basso a destra, nei menu, c'è la piccola scritta "Backspace: Indietro" con la sua cornice.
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
