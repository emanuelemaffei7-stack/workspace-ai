# STAR WAR!

Note della patch 1.2 · 27 dicembre 2026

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

**P** = pausa durante la partita.

---

## Novità

### Menu
- Nuovo menu principale: GIOCA e COME SI GIOCA.
- GIOCA apre un sottomenu: 1 VS 1, 1 VS CPU, INDIETRO.
- COME SI GIOCA: la schermata con le regole e i comandi.
- Menu pausa (tasto P): RIPRENDI, RICOMINCIA, MENU PRINCIPALE.
- La schermata della vittoria ha lo stesso velo scuro della pausa.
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
- Musichetta di sottofondo, una marcia eroica in mi minore scritta per il gioco (non e' il vero tema di Star Wars). Ha una melodia e un basso, suona solo durante la partita e ricomincia da capo a ogni nuova partita. Si spegne con `MUSIC_ON = false`.

### Nomi
- Le due fazioni si chiamano RESISTENZA (rossa) e IMPERO (blu).
- Codice segreto: solo nella partita 1 VS 1, apri la pausa (P) e digita `2 4 7 9 9 4`. I nomi diventano KYRUS e MAVY, con un suono di conferma. Contro il computer non funziona. Con Ricomincia o tornando al menu i nomi tornano RESISTENZA e IMPERO.
- La schermata della vittoria scrive "VINCE LA RESISTENZA", "VINCE L'IMPERO", oppure "VINCE KYRUS" e "VINCE MAVY" (senza articolo) dopo il codice.

### Gioco
- Gravita' della Morte Nera: tira le navi, piu' forte quando sono vicine.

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
| `THRUST` | 0,25 | motore e retromarcia |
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
