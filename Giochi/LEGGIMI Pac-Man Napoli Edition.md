# PAC-MAN NAPOLI EDITION

Note della patch · 30 dicembre 2026 · **Versione 1.2**

Pac-Man a tema Napoli: sei una fetta di ananas che scappa dai napoletani per impossessarsi di una pizza.
Il gioco è in `Giochi/Pac-Man Napoli Edition.html`. Si apre con un doppio clic in Chrome. Per vedere lo sfondo con la foto di Napoli serve anche `sfondo-napoli-pixel.png`, nella stessa cartella.
*Prima si chiamava Pakkuman.*

- **Online:** https://workspace-ai-ashen.vercel.app

---

## Patch 1.2 · Menu, difficoltà e tre pizze

### Novità
- **Numero di versione** in basso a sinistra nel menu principale (“VERSION 1.2”). È **cliccabile**: apre le **Patch notes** con la storia di tutte le versioni. Si scorre con la rotella o con su/giù, si torna indietro con Backspace o col pulsante in basso.
- **Menu principale a sette voci**: Gioca, Regole, Comandi, Statistiche, Impostazioni, Riconoscimenti, Esci. Nell'animazione corrono tutti e cinque i fantasmi.
- **Statistiche**: una tabella a righe a strisce con record, partite giocate, livelli finiti, puntini, pillole grandi, fantasmi e pizze mangiati, vite perse. I numeri restano salvati nel browser (il record non si perde più alla chiusura della pagina).
- **Impostazioni** con tre sottomenu:
  - **Audio**: due cursori da 0 a 10, uno per gli effetti e uno per la musica. Si regolano con sinistra/destra o cliccando sulle tacche.
  - **Schermo**: schermo intero sì/no e bersagli dei fantasmi sì/no.
  - **Lingua**: *Italiano* e *Napoletano*. Il cursore parte dalla lingua in uso e la scelta resta salvata.
- **Napoletano**: scegliendolo, tutto il gioco cambia subito (menu, regole, comandi, statistiche, difficoltà, game over, titoli di coda, pausa). I testi sono nell'elenco `NAP` del file (italiano → napoletano). La traduzione è fatta da Claude: conviene farla controllare a un napoletano. Le patch notes restano in italiano.
- **Riconoscimenti**: titoli di coda che scorrono dal basso verso l'alto, con il titolo del gioco in alto. Kyrus Productions, direzione, produzione, game design, programmazione, Pac-Man (Namco, 1980) e supporto morale (Marialucia Briamonte, Mattia Esposito, Francesco Di Zenzo). In fondo la frase “E se a te piace la pizza con l'ananas non ci fa niente!” e il ringraziamento.
- **Selettore di difficoltà** dopo Gioca. Ogni livello cambia vite, velocità dei fantasmi, durata della paura, quando esce la prima pizza, l'attesa tra le pizze e quanto è cattivo Ciro:

| Livello | Vite | Fantasmi | Paura | Prima pizza (puntini rimasti) | Attesa pizza | Ciro (velocità extra / raggio) |
|---|---|---|---|---|---|---|
| Facile | 7 | 8,5 | 14 s | 220 | 4 s | +0,5 / 6 |
| Normale | 5 | 9,5 | 10 s | 200 | 5 s | +1,5 / 9 |
| Difficile | 3 | 10 | 6 s | 170 | 6 s | +1,8 / 11 |
| Estremo | 2 | 10,5 | 3 s | 140 | 7 s | +2 / 13 |

  Ricomincia e Rigioca usano l'ultima difficoltà scelta.
- **Tre pizze per livello**: il livello si completa prendendo tre pizze, una alla volta e **ogni volta in un posto a caso** del labirinto (mai nella casa dei fantasmi, nel tunnel o troppo vicino a Pac-Man). La prima esce quando restano pochi puntini (`FRUTTA_QUANDO`, dipende dalla difficoltà); dopo ogni pizza presa, la successiva esce dopo qualche secondo (`PIZZA_ATTESA`). Se Pac-Man muore, la pizza di turno sparisce e riappare nello stesso posto dopo qualche secondo.
- **Icone delle pizze** in alto, tra i punti e il record: grigie (bianco e nero) quelle non ancora prese, a colori quelle già prese.
- **Ciro protegge la pizza**: prima della pizza punta il centro. Appena una pizza è fuori la protegge, corre di più (`CIRO_EXTRA`), le gira stretto attorno a due caselle e, se Pac-Man si avvicina (`CIRO_RAGGIO`), lo insegue. Presa la pizza, passa a proteggere la successiva.
- **A ogni livello tutto diventa più difficile**: i fantasmi corrono di 0,4 in più (fino a 2 più di Pac-Man), la paura dura il 10% in meno (minimo 1,5 s), la prima pizza esce 10 puntini più tardi (minimo 60), le pizze arrivano più lentamente e Ciro corre di più e si accorge di Pac-Man da più lontano. Se ne occupa la funzione `applicaLivello()`.
- **Game over nuovo**: titolo “I napoletani ti hanno preso”, tabella con punti, record (o “Nuovo record!”), livello e pizze mangiate, e sotto il menu *Rigioca* (stessa difficoltà), *Difficoltà* e *Menu principale*.
- **Menu di pausa a sette voci**: Riprendi, Ricomincia, Regole, Comandi, Statistiche, Impostazioni, Menu principale. Le quattro pagine si aprono dalla pausa e il pulsante *Torna alla pausa* riporta alla pausa senza perdere la partita.
- **Pausa automatica**: se durante la partita si cambia scheda o finestra del browser, il gioco si mette in pausa da solo.
- **Musica dei menu**: una versione di *'O sole mio* fatta col codice (strofa in La minore, ritornello in La maggiore, triangolo per la melodia e il basso). Suona nel menu principale e in tutti i sottomenu, ma non in pausa né nel game over. Segue il cursore Musica delle Impostazioni. È un'elaborazione scritta a orecchio, non lo spartito originale: le note sono nelle liste `MELODIA_MENU` e `BASSO_MENU`.
- **Mouse nei menu**: il cursore sceglie la voce e il clic sinistro la conferma. Ogni pagina ha in basso il pulsante col contorno (*Torna al menu principale*, *Torna alla pausa* o *Indietro*).

### Modifiche
- **Regole riscritte**, con la storia: sei una fetta di ananas che scappa dai napoletani per impossessarsi di una pizza. Ogni regola sta su una sola riga, poi l'elenco dei cinque napoletani.
- **Comandi** aggiornati (anche Backspace e mouse): il tasto in giallo e più grande, sotto cosa fa.
- **Per tornare indietro** nelle pagine si usa solo Backspace o il mouse: Invio non torna più indietro. Backspace nel menu di pausa riprende la partita.
- Tolte le scritte dei comandi in fondo al menu principale.
- Il **pulsante in basso** delle pagine mostra “Torna alla pausa” quando si arriva dalla pausa.
- **Schermo intero**: mostra anche lo sfondo di Napoli e la cornice.

### Correzioni
- I fantasmi dell'animazione del menu non spariscono più prima di arrivare al bordo.
- La posizione del mouse tiene conto della cornice barocca: i pulsanti si cliccano dove si vedono.

---

## Patch 1.1 · Menu a quattro voci · 28 dicembre

- Il menu principale passa a quattro voci: **Gioca, Regole, Comandi, Esci**. *Esci* riporta al sito con l'elenco dei giochi (dopo mezzo secondo, per sentire il suono).
- *Regole e comandi* diventano due pagine separate. Si torna indietro con Backspace.

---

## Patch 1.0 · Nasce la Napoli Edition · 27 dicembre

Da Pakkuman a Pac-Man Napoli Edition.

### Novità
- **Pac-Man è una fetta di ananas**: buccia scura, centro chiaro, fibre. La bocca si apre e si chiude come prima.
- **Il frutto speciale è una pizza margherita** (11x11 pixel), con 300 punti di bonus.
- **Nuovo labirinto**: un quartiere di Napoli, con vie lunghe, isolati diversi e una piazza in alto al centro. Controllato con uno script: nessun vicolo cieco, tutti i 273 puntini raggiungibili. Casa dei fantasmi, tunnel e partenza di Pac-Man sono come prima.
- **Fantasmi napoletani**: Gennaro, Pasquale, Aniello, Enzo e il quinto, Ciro.
- **Musica di sottofondo**: una tarantella in La minore (melodia di 48 note e basso di 16), che riparte a ogni round.
- **Suoni nuovi** per pizza, livello finito, game over, pausa e menu (sezione 1, righe `SUONO_*`).
- **Menu principale** con due voci (*Gioca* e *Regole e comandi*), **menu di pausa** (tasto P) con *Riprendi*, *Ricomincia*, *Menu principale*, e scritta **Game Over** gialla.
- **Colori a tema Napoli**: giallo ananas per Pac-Man e titoli, sfumature di azzurro per fantasmi, muri e puntini, sfondo blu notte.
- **Font**: un Google Font in stile corsivo (caricato da internet).
- **Sfondo con la foto di Napoli**, tagliata a metà e messa ai lati dello schermo, pixelata (320x226 pixel). Il pavimento del labirinto resta sempre blu.
- **Cornice barocca** dorata attorno al gioco, anche questa pixelata. Nel codice (commento sopra `canvas`) c'è la vecchia cornice azzurra con i valori per ripristinarla.
- **Titolo su due righe**: “Pac-Man” sopra, “Napoli Edition” sotto. Si rimpicciolisce da solo se non entra.
- **Bonus dell'esercizio completati**: il bug di Pinky del 1980 (`PINKY_ANTICIPO`), Ciro con la sua regola (`ciroTarget`, `USCITA_FANTASMI`), Cruise Elroy per Gennaro (`ELROY_PUNTINI`, `ELROY_EXTRA`) e la frutta (`FRUTTA_QUANDO`, `FRUTTA_DURATA`, `FRUTTA_PUNTI`).

### Correzioni
- Il titolo veniva tagliato nel menu (“Man Napoli Ed”): ora si rimpicciolisce da solo.
- Lo sfondo con la foto non si vedeva, perché il motore ridipingeva la pagina a ogni fotogramma: ora è sul livello `html`.
- Il timer della frutta veniva scalato due volte: ora una sola.
- Ciro usciva dalla casa dei fantasmi, aveva lo stesso colore di Pac-Man e non aveva un tempo d'uscita: sistemato.

### Provato e tolto
- Maglietta del Napoli sui fantasmi (prima con l'immagine, poi disegnata a pixel): non convinceva, tolta del tutto.
- Schermo e cornice allargati fino ai bordi della finestra: rimessi come prima.

### Suoni
| Evento | Variabile |
|---|---|
| Inizio partita | `SUONO_START` |
| Puntino | `SUONO_PUNTINO` |
| Pillola grande | `SUONO_PILLOLA` |
| Fantasma mangiato | `SUONO_FANTASMA` |
| Pac-Man preso | `SUONO_MORTE` |
| Pizza mangiata | `SUONO_PIZZA` |
| Livello finito | `SUONO_LIVELLO` |
| Game Over | `SUONO_GAMEOVER` |
| Pausa | `SUONO_PAUSA` |
| Muoversi nel menu | `SUONO_MENU` |
| Confermare | `SUONO_CONFERMA` |

---

## Prima della 1.0 · Pakkuman

Il file del corso (Lezione 2, Esercizio 2) è un Pac-Man con i quattro fantasmi classici e un menu in cui si inizia con Invio. Confrontando il file originale con la versione salvata nella cronologia di git, prima della Napoli Edition era già stato personalizzato (11 novembre):
- titolo in giapponese e font Tiny5 Duo;
- colori diversi: Pac-Man viola, fantasmi verde, blu, marrone e oro, muri gialli;
- più veloce (Pac-Man a 10, fantasmi a 9,5, paura a 6) e labirinto cambiato;
- 5 vite, il doppio dei punti (20 per puntino, 100 per la pillola, 500 per il primo fantasma), fantasmi blu per 10 secondi;
- Clyde si spaventa a 5 caselle, ondate più lunghe e bersagli nascosti all'inizio;
- suoni nuovi e volume 0,7;
- tasto P per la pausa e Pac-Man che lampeggia quando muore.

---

## Comandi
| Tasto | Cosa fa |
|---|---|
| Frecce o W A S D | muovono la fetta di ananas; nei menu scelgono la voce |
| Invio o Spazio | confermano nei menu |
| P | pausa |
| T | mostra dove vanno i fantasmi |
| Backspace | indietro nelle pagine; nella pausa riprende la partita |
| Mouse | sceglie e conferma nei menu |

## Cosa è stato modificato nel file
- **Sezione 1 (IMPOSTAZIONI)**: colori, titolo, font, valori dei bonus, musica, suoni.
- **Sezione 2 (IL GIOCO)**: labirinto, disegno di Pac-Man e della pizza, menu e tutte le pagine, difficoltà, pizze, Ciro, lingua, musica, `TIC()`.
- **Sezione 3 (MOTORE DEL GIOCO)**: solo il minimo: i testi passano dalla funzione `tr()` per la traduzione.
- **CSS** (`<style>`): sfondo, cornice, font.

## File della cartella
| File | Stato |
|---|---|
| `Pac-Man Napoli Edition.html` | il gioco (ex `Pakkuman.html`) |
| `sfondo-napoli-pixel.png` | **serve al gioco**: va caricato insieme all'HTML (online, altrimenti i lati restano blu) |
| `sfondo-napoli.jpg` | copia della foto originale, non più usata: si può cancellare |

## Note
- Il font viene scaricato da Google: senza internet si vede un carattere di riserva.
- Le musiche e i suoni sono fatti dal codice e non sono stati ascoltati da chi ha scritto la patch: conviene ascoltarli e regolare `VOLUME`, `ONDA` e le singole `SUONO_*`.
- Le patch 1.0, 1.1 e 1.2 sono un raggruppamento fatto a posteriori dalla cronologia git e dal file originale del corso: l'ordine esatto delle singole modifiche può differire.
- Credits: Kyrus Productions: Emanuele Maffei, Claudio Codice. Gioco originale: Pac-Man, Namco (1980).
