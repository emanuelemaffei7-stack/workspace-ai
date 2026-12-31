# STAR WAR!

Note della patch 1.4

Il gioco era Spacewar!, poi diventato Spacewar! Reload e adesso Star War!, ispirato a Star Wars.

---

## Come si gioca

Colpisci l'avversario per fare un punto.
Il primo che arriva a 10 punti vince.
La Morte Nera ti risucchia con il suo raggio traente e se ti avvicini troppo la tua nave esplode, e il punto va all'avversario.

| Fazione | Gira | Motore | Freno | Spara |
|---|---|---|---|---|
| **RESISTENZA** (X-wing, rossa) | A / D | W | S | SPAZIO |
| **IMPERO** (caccia TIE, blu) | frecce sinistra / destra | freccia su | freccia giu | M |

Contro il computer l'X-wing si guida anche con le frecce e M.

**P** = pausa durante la partita. **BACKSPACE** = torni indietro nei menu.

---

## Novità della patch 1.4

### Menu
- Tutti i menu si usano anche con il mouse: il cursore sceglie la voce, il clic sinistro la conferma.
- SPAZIO conferma come INVIO (alla fine di una partita c'e' mezzo secondo di attesa, per non confermare per sbaglio mentre si spara).
- La voce scelta e' una spada laser, con elsa e alone luminoso al posto di `> <`.
- Menu piu' piccoli e centrati, logo abbassato, stella arancione spostata.
- La scritta Backspace e' sostituita da un pulsante in basso a destra: INDIETRO (in GIOCA e IMPOSTAZIONI) oppure TORNA AL MENU PRINCIPALE / TORNA ALLA PAUSA (in REGOLE, COMANDI, RICONOSCIMENTI). Verde, giallo col mouse sopra.
- REGOLE e COMANDI riorganizzati e centrati.
- Menu principale a sei voci: GIOCA, REGOLE, COMANDI, IMPOSTAZIONI, RICONOSCIMENTI, ESCI. La pausa ha anche IMPOSTAZIONI.
- In basso a sinistra del menu principale c'e' "Version 1.4". E' cliccabile e apre le **note della patch**: una pagina che scorre (rotella, trascinamento, W/S, frecce) con le novita' di tutte le versioni, dalla 1.0 alla 1.4. Il pulsante in basso a destra torna al menu.

### Impostazioni e riconoscimenti
- AUDIO: volume di effetti e musica da 0 a 10 (frecce o clic a sinistra/destra).
- SCHERMO: schermo intero.
- SPADA LASER: colore della spada a scelta tra verde, blu, giallo, viola, bianco, rosso (non viene salvato: a ogni apertura del gioco torna verde).
- RICONOSCIMENTI: i titoli scorrono dal basso verso l'alto.

### Gioco
- Dopo 1 VS CPU si sceglie la difficolta': FACILE, NORMALE (i valori di prima) o DIFFICILE. Cambiano `AI_AIM`, `AI_RELOAD_TIME`, `AI_WOBBLE` e `AI_RANGE`. L'equilibrio non e' stato provato in partita.
- Nel menu di fine partita contro il computer c'e' CAMBIA DIFFICOLTA'.

---

## Novità della patch 1.3


### Menu
- Nuovo menu principale con quattro voci: GIOCA, REGOLE, COMANDI, ESCI.
- GIOCA apre un sottomenu: 1 VS CPU, 1 VS 1, INDIETRO. BACKSPACE torna al menu principale.
- REGOLE: una pagina con un punto elenco per ogni regola, una riga per regola. L'ultima dice che se la Morte Nera ti risucchia il punto va all'avversario. Il numero di punti per vincere si legge dalle impostazioni.
- COMANDI: una pagina a due colonne, X-WING e CACCIA TIE, con i tasti letti dalle impostazioni delle navi. Sotto, la pausa e la nota sulle frecce e M contro il computer.
- ESCI riporta al sito hub (`Sito Hub/Kyrus.html`) dopo mezzo secondo, il tempo del suono.
- Nelle pagine REGOLE e COMANDI c'e' la scritta "Backspace: indietro" in basso a destra. BACKSPACE (o INVIO) torna al menu.
- Menu pausa (tasto P): RIPRENDI, RICOMINCIA, REGOLE, COMANDI, MENU PRINCIPALE. REGOLE e COMANDI aperti dalla pausa tornano alla pausa. P o BACKSPACE riprendono la partita.
- Nuovo menu di fine partita: il titolo "VINCE LA RESISTENZA" o "VINCE L'IMPERO", poi RIVINCITA (stesso avversario, punti a zero) e MENU PRINCIPALE. BACKSPACE (non scritto sullo schermo) torna al menu principale.
- La schermata della vittoria ha lo stesso velo scuro della pausa.
- Tolte le scritte "su/giu + INVIO" dal menu principale e dalla pausa.
- Il logo e' giallo, come quello di Star Wars, ed e' centrato.
- Voci scelte in verde, come la spada laser di Luke.

### Aspetto
- Sfondo nero con stelle di sette colori chiari: giallo, bianco, arancione, rosso, blu, viola, rosa. Quattro stelle sono piu' grandi.
- Quattro pianeti sullo sfondo, solo decorativi, di grandezze e in posti diversi: Hoth, Naboo, Tatooine, Mustafar.
- La stella al centro e' ora la Morte Nera: sfera grigia con ombra, solco all'equatore e parabola del superlaser. Raggio 9 pixel.
- La nave rossa e' un X-wing e la blu e' un caccia TIE, visti dall'alto. I motori dell'X-wing si accendono quando acceleri.
- Gli spari sono rettangolini lunghi, rossi per l'X-wing e verdi per il TIE.
  - X-wing: due colpi, uno per ala, dai cannoni sulle punte. Sono inclinati appena verso il centro e si incontrano lontano davanti alla nave.
  - TIE: un colpo con due raggi vicini.

### Suoni
- Un suono di sparo diverso per l'X-wing e per il TIE, fatto di piu' toni sovrapposti (il "pew" dei blaster).
- Musichetta di sottofondo, una marcia eroica in mi minore scritta per il gioco (non e' il vero tema di Star Wars). Ha una melodia e un basso, suona nel menu principale, in partita e nel menu di fine partita (non nella pausa) e ricomincia da capo a ogni nuova partita. Parte al primo tasto premuto, perche' il browser accende l'audio solo allora. Si spegne con `MUSIC_ON = false`.
- Suoni dei menu: un "tic" acuto per spostarsi, due note che salgono per confermare, due note che scendono per tornare indietro (`soundMove`, `soundConfirm`, `soundBack`).
- Un suono tutto suo per ESCI (quattro note che scendono, `soundExit`).
- Un suono per l'inizio della partita (`soundStart`).
- Un suono per la vittoria, un arpeggio che sale (`soundVictory`), e uno per la sconfitta, note basse che scendono (`soundDefeat`). La sconfitta suona solo contro il computer, quando vince lui.

### Nomi
- Le due fazioni si chiamano RESISTENZA (rossa) e IMPERO (blu).
- Codice segreto: solo nella partita 1 VS 1, apri la pausa (P) e digita `2 4 7 9 9 4`. I nomi diventano KYRUS e MAVY, con un suono di conferma. Contro il computer non funziona. Con Ricomincia o tornando al menu i nomi tornano RESISTENZA e IMPERO.
- La schermata della vittoria scrive "VINCE LA RESISTENZA", "VINCE L'IMPERO", oppure "VINCE KYRUS" e "VINCE MAVY" (senza articolo) dopo il codice.

### Gioco
- Gravita' della Morte Nera: tira le navi, piu' forte quando sono vicine.
- Contro il computer l'X-wing si guida anche con le frecce e M (i tasti dell'Impero). Nella partita 1 VS 1 non cambia niente.
- Il motore accelera meno: `THRUST` e retromarcia da 0,25 a 0,12.

---

## Fixes

- `fire()`: i colpi non si vedevano, perche' la velocita' della nave era scritta `SpeedX` con la maiuscola (la proprieta' si chiama `speedX`) e il calcolo dava NaN. Inoltre `BULLET_SPEED` non veniva usata. Ora il colpo parte davanti alla nave e vola alla velocita' giusta.
- `explode()`: mancavano le parentesi di `Math.random()`, `Math.cos()` e `Math.sin()`, creava una sola particella e il suono era fuori dalla funzione. Ora fa 20 particelle in tutte le direzioni.
- `onHit()`: se due navi si scontravano il gioco si fermava con un errore, perche' chi ha sparato non c'e' (`null`). Ora il controllo della vittoria e' dentro "se c'e' chi ha sparato".
- `bullets` e `particles` partivano come `[10]` e `[20]` (una lista con un numero dentro) invece che vuote `[]`.
- Le collisioni:
  - contano i bordi dello schermo: un colpo dall'altra parte del bordo colpiva troppo lontano (`wrappedDistance`)
  - `HIT_DISTANCE` 10 -> 8, la grandezza vera delle navi
  - scontro tra navi: 8 -> 12 pixel (`CRASH_DISTANCE`)
- I colpi che escono dallo schermo spariscono, e non rientrano piu' dal lato opposto.
- La gravita' era troppo debole per sentirsi: 0,002 -> 0,008.

---

## Impostazioni

| Nome | Valore | Cosa fa |
|---|---|---|
| `THRUST` | 0,12 | motore e retromarcia |
| `MAX_SPEED` | 2 | velocità massima |
| `FRICTION` | 0,985 | la nave rallenta da sola |
| `TURN_SPEED` | 0,10 | quanto gira |
| `BULLET_SPEED` | 4 | velocità dei colpi |
| `RELOAD_TIME` | 10 | fotogrammi tra due colpi |
| `HIT_DISTANCE` | 8 | grandezza del bersaglio |
| `CRASH_DISTANCE` | 12 | scontro tra navi |
| `POINTS_TO_WIN` | 10 | punti per vincere |
| `GRAVITY` | 0,008 | forza della Morte Nera a 50 pixel |
| `STAR radius` | 9 | grandezza della Morte Nera |
| `AI_*` | | la difficoltà del computer |
| `SECRET_CODE` | | il codice per i nomi segreti (in pausa) |
| `MUSIC_ON` | true | false = niente musica |
| `MUSIC_STEP_FRAMES` | 12 | fotogrammi per nota (piu' piccolo = piu' veloce) |
