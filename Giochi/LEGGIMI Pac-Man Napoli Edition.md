# Pac-Man Napoli Edition: note della patch

Data: 27 dicembre 2026

File del gioco: `Pac-Man Napoli Edition.html` (si apre con doppio clic in Chrome). Prima si chiamava `Pakkuman.html`.
Per far vedere lo sfondo serve anche `sfondo-napoli-pixel.png`, nella stessa cartella.

---

## Novità

### Menu e schermate
- **Menu principale** con due voci, *Gioca* e *Regole e comandi*. Si sceglie con le frecce (o W/S) e si conferma con Invio o Spazio. La fetta di ananas indica la voce scelta.
- **Titolo su due righe**: "Pac-Man" sopra, "Napoli Edition" sotto. Si rimpicciolisce da solo se non entra nello schermo.
- **Pagina "Regole e comandi"**: comandi, regole del gioco ed elenco dei cinque fantasmi, dentro i riquadri. "premi Invio per tornare" è in basso a destra.
- **Menu della pausa** (tasto P) con tre voci: *Riprendi*, *Ricomincia*, *Menu principale*.
- Scritta **Game Over** gialla, come il logo.
- Riquadro semplice (una riga azzurra) attorno ai testi dei menu.

### Gioco
- **Pac-Man è una fetta di ananas**: buccia scura, centro chiaro, fibre. La bocca si apre e si chiude come prima.
- **Il frutto speciale è una pizza margherita** (11x11 pixel), con 300 punti di bonus.
- **Nuovo labirinto**: un quartiere di Napoli, con vie lunghe, isolati diversi e una piazza in alto al centro. Controllato con uno script: nessun vicolo cieco, tutti i 273 puntini raggiungibili. Ho tenuto uguali casa dei fantasmi, tunnel e partenza di Pac-Man.
- **Musica di sottofondo**: una tarantella in La minore (melodia di 48 note e basso di 16), che riparte a ogni round.

### Bonus completati (scritti da te)
- **Bug di Pinky del 1980**: quando Pac-Man va in su, Pinky mira anche a sinistra (`PINKY_ANTICIPO`).
- **Quinto fantasma, Ciro**: ha la sua regola di inseguimento (`ciroTarget`), il suo colore e la sua uscita dalla casa (`USCITA_FANTASMI`).
- **Cruise Elroy**: Gennaro (Blinky) accelera quando restano 30 puntini o meno (`ELROY_PUNTINI`, `ELROY_EXTRA`).
- **Frutta**: compare dopo 100 puntini mangiati e dura 9 secondi (`FRUTTA_QUANDO`, `FRUTTA_DURATA`, `FRUTTA_PUNTI`).

### Grafica
- **Colori a tema Napoli**: giallo ananas per Pac-Man e titoli, sfumature di azzurro per fantasmi, muri e puntini, sfondo blu notte.
- **Fantasmi napoletani**: Gennaro, Pasquale, Aniello, Enzo, Ciro.
- **Font**: un Google Font in stile corsivo (caricato da internet).
- **Sfondo con la foto di Napoli**, tagliata a metà e messa ai lati dello schermo. Il pavimento del labirinto resta sempre blu. La foto è pixelata (320x226 pixel).
- **Cornice barocca** dorata attorno al gioco, anche questa pixelata. Nel codice (nel commento sopra `canvas`) c'è la vecchia cornice azzurra con i valori per ripristinarla.

### Suoni
Tutti nuovi, tranne la musica di sottofondo. Sono nella sezione 1, righe `SUONO_*`.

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

### File
- Il gioco è stato rinominato da `Pakkuman.html` a `Pac-Man Napoli Edition.html`.

## Correzioni
- Il titolo veniva tagliato nel menu ("Man Napoli Ed"). Ora si rimpicciolisce da solo, ed è su due righe.
- Lo sfondo con la foto non si vedeva, perché il motore ridipingeva la pagina a ogni fotogramma. Ora lo sfondo è sul livello `html`.
- Il timer della frutta veniva scalato due volte (frutta troppo corta). Ora si scala una volta sola.
- Ciro usciva fuori dalla casa dei fantasmi, aveva lo stesso colore di Pac-Man e non aveva un tempo d'uscita. Sistemato.

## Provato e tolto
- Maglietta del Napoli sui fantasmi (prima con l'immagine, poi disegnata a pixel): non convinceva, tolta del tutto.
- Schermo e cornice allargati fino ai bordi della finestra: rimessi come prima.

---

## Cosa è stato modificato
- **Sezione 1 (IMPOSTAZIONI)**: colori, titolo, font, valori dei bonus, musica, suoni.
- **Sezione 2 (IL GIOCO)**: labirinto, disegno di Pac-Man e della pizza, menu, regole, pausa, musica, regole dei fantasmi e della frutta, `TIC()`.
- **Sezione 3 (MOTORE DEL GIOCO)**: non toccata.
- **CSS** (`<style>`): sfondo, cornice, font.

## File della cartella
| File | Stato |
|---|---|
| `Pac-Man Napoli Edition.html` | il gioco (ex `Pakkuman.html`), modificato |
| `sfondo-napoli-pixel.png` | nuovo, **serve al gioco** (va caricato insieme all'HTML) |
| `sfondo-napoli.jpg` | copia della foto originale, non più usata: si può cancellare |

## Da sapere
- Dopo il cambio di nome, il link nella pagina `Sito Hub/Kyrus.html` (riga 77) punta ancora a `../Giochi/Pakkuman.html`, che non esiste più. Va aggiornato a `../Giochi/Pac-Man Napoli Edition.html`.
- Suoni, pausa e menu sono stati controllati nel codice e con screenshot, ma l'audio non è stato ascoltato da chi ha scritto la patch: ascoltalo e regola `VOLUME`, `ONDA` e le singole `SUONO_*`.
- Per usare il gioco online (Vercel o GitHub) carica anche `sfondo-napoli-pixel.png`, altrimenti i lati restano blu.
- Il font viene scaricato da Google: senza internet si vede un carattere di riserva.
- Tutte le modifiche sono ancora da salvare con Git (commit e push).
