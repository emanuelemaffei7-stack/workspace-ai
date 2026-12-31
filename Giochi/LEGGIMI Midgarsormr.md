# MIDGARSORMR

Note della patch 1.1

Il gioco era Snake, l'Esercizio 2 di Programmazione I, e adesso e' Midgarsormr: un serpentone verde che striscia in una palude, ispirato al mostro di Final Fantasy VII e ai suoi chocobo.

---

## Come si gioca

Sei il Midgarsormr, il serpente delle paludi delle Grasslands, e ti nutri solo di chocobo.

Il serpente mangia i chocobo e si allunga.
Se si morde la coda, la partita finisce.
Ogni 5 chocobo ne compare uno NERO, piu' grande: vale 500 punti, ma sparisce dopo 5 secondi se non lo prendi.
Ogni 3 chocobo compare un KYACTUS (al massimo 3 insieme): se lo tocchi perdi un pezzo di coda, e se il serpente e' lungo uno la partita finisce.
I bordi del campo sono aperti: esci da un lato e rientri dall'altro.
Nell'acqua il serpente e i chocobo si vedono sott'acqua.
Dopo GIOCA si sceglie la difficolta': FACILE (velocita' al 70%), NORMALE o DIFFICILE (130%).

| Tasto | Cosa fa |
|---|---|
| frecce oppure W A S D | gira |
| INVIO o SPAZIO | conferma nei menu |
| mouse | sceglie e conferma in tutti i menu |
| Backspace | torna indietro nei menu (dalla pausa riprende la partita) |
| P | pausa durante la partita |

---

## Novità della patch 1.1

### Menu
- Il menu principale ha due colonne: GIOCA, REGOLE, COMANDI | STATISTICHE, IMPOSTAZIONI, RICONOSCIMENTI, con ESCI al centro in basso. ESCI riporta alla pagina dei giochi.
- Tutti i menu si usano anche con il mouse: passandoci sopra si sceglie la voce, il clic conferma.
- Il serpente del menu scorre come in Pac-Man: esce da un lato e rientra dall'altro.
- Dopo GIOCA si apre la scelta della DIFFICOLTA' (FACILE, NORMALE, DIFFICILE): cambia la velocita' di partenza e l'accelerazione.
- REGOLE ha la storia del Midgarsormr e, come COMANDI, e' un elenco con una voce per riga.
- STATISTICHE: una tabella con partite giocate, record, punti totali, chocobo mangiati, chocobo neri, serpente piu' lungo e tempo di gioco. Si azzerano chiudendo la pagina.
- IMPOSTAZIONI: AUDIO (effetti e musica, 10 tacche, al massimo all'inizio) e SCHERMO (schermo intero, effetto retro').
- RICONOSCIMENTI: i titoli di coda scorrono sotto il titolo del gioco.
- Il menu pausa ha anche REGOLE, COMANDI, STATISTICHE e IMPOSTAZIONI. Dalle pagine aperte dalla pausa la musica resta ferma, e Backspace riprende la partita.
- Il game over ha il suo menu: RIGIOCA, DIFFICOLTA', STATISTICHE e MENU PRINCIPALE. DIFFICOLTA' apre la stessa schermata che si vede dopo GIOCA.
- "Version 1.1" in basso a sinistra e' cliccabile: apre le NOTE DELLA PATCH (si scorrono con frecce o W/S, rotella o trascinando col mouse).
- Le finestre hanno un bordo piu' sottile, un po' pixelato, con gli angoli arrotondati.

### Aspetto
- I chocobo sono ridisegnati in pixel art 16x16: contorno scuro, testa tonda con occhio grande e iride azzurra, becco grosso, ala a piume, zampe corte con i piedi larghi. Il colore del corpo cambia (giallo, blu, bianco, rosa, rosso, viola).
- Il chocobo nero e' lo stesso sprite, ma il doppio piu' grande (`GRANDEZZA_ORO` 2).
- Il kyactus e' un nuovo sprite 22x22: tre spine in testa, occhi e bocca ovali neri, braccia e gambe piegate in sensi opposti.

### Suoni
- Due note che salgono quando si entra in un menu e due che scendono quando si esce.
- Il volume generale e' circa il 20% piu' basso di prima; effetti e musica partono al massimo nelle impostazioni.

### Gioco
- I kyactus: ogni `CACTUAR_OGNI` (3) chocobo ne compare uno, al massimo `CACTUAR_MAX` (3) nel campo. Toccarli toglie `CACTUAR_DANNO` (1) pezzo di coda; se non c'e' piu' niente da perdere la partita finisce.
- Le tre difficolta' moltiplicano `VELOCITA` e `ACCELERA` per 0,7 / 1 / 1,3 (tabella `DIFFICOLTA`).
- L'accelerazione per ogni chocobo e' piu' lieve (`ACCELERA` da 0,2 a 0,1).

---

## Novità della patch 1.0

### Menu
- Nuovo menu principale: GIOCA e COME SI GIOCA. Si sceglie con su/giu' (o W/S) e INVIO.
- COME SI GIOCA: la schermata con le regole. I numeri (punti, secondi, ogni quanti chocobo arriva quello nero) sono letti dalle impostazioni, quindi sono sempre giusti. "INVIO per tornare al menu" sta in basso a destra.
- Menu pausa (tasto P): RIPRENDI, RICOMINCIA, MENU PRINCIPALE. Mentre il gioco e' fermo il chocobo nero non scade.
- Le finestre sono in stile Final Fantasy VII: blu in diagonale, elettrico in alto a sinistra e molto scuro in basso a destra, con un bordo bianco spesso 2 pixel, un filo grigio dentro e gli angoli a scalini (pixel art).
- La voce scelta ha un riquadro scuro dietro il testo, le altre sono piu' spente. Il testo ha un'ombra scura.
- Il menu principale ha la palude di sfondo e il serpente di esempio con lo stesso stile della partita.
- Il game over ha la stessa finestra blu.

### Aspetto
- Il serpente ha i toni di verde del Midgarsormr: la testa e' verde giallastra con due occhi arancioni che guardano dove va, il corpo cambia tono di verde pezzo dopo pezzo (`COLORI_SQUAME`), ogni pezzo ha un contorno scuro e un riflesso sulla squama.
- Il terreno e' una palude disegnata pixel per pixel: acqua con striature chiare e zone piu' profonde, fango marrone, muschio, ciuffi d'erba e canne sulla riva, ninfee e riflessi che brillano a turno. Ogni partita ha una palude diversa.
- Il cibo non e' piu' un pallino ma un chocobo in pixel art, 8x8. Quelli normali hanno un colore a caso (giallo, blu, bianco, rosa, rosso, viola) e lo cambiano ogni volta che riappaiono.
- Il chocobo speciale e' NERO (e non piu' dorato) ed e' piu' grande: 1,5 volte gli altri.
- Dove c'e' acqua il serpente, i chocobo e il chocobo nero si vedono come sott'acqua, con un velo che prende il colore e le striature dell'acqua.
- Il font e' Cinzel, da Google Fonts, e il testo e' un po' piu' piccolo (`GRANDEZZA_FONT` 0,85).

### Suoni
- Tutte le melodie sono nuove, scelte a caso dentro una scala pentatonica (suonano bene comunque): inizio partita, cibo, curva, game over, record.
- Il suono del RECORD ora parte nel momento in cui superi il record, e non a fine partita. Suona una volta sola per partita.
- Il chocobo nero ha una piccola melodia di 4 note.
- Un tuffo (tonfo grave e fruscio) quando la testa entra in acqua.
- Musichetta di sottofondo, un brano in re minore di 8 battute scritto per il gioco (non e' il vero tema di Final Fantasy VII). Ha un arpeggio come un'arpa, un basso e una melodia. Suona nel menu e in partita, si ferma in pausa e a game over. Si spegne con `MUSICA_ATTIVA = false`.

### Gioco
- Il serpente muore se si morde (`hitsItself`).
- Il chocobo nero: compare ogni `ORO_OGNI` chocobo mangiati, vale `PUNTI_ORO` punti e fa crescere il serpente il doppio. Sparisce dopo `DURATA_ORO` secondi.
- 3 cibi sullo schermo insieme (`NUMERO_CIBI`).
- La velocita' aumenta un po' a ogni chocobo mangiato (`ACCELERA`).

---

## Fixes

- `hitsItself()`: restituiva sempre false, quindi il serpente poteva mordersi senza che succedesse niente. Ora usa `onSnake()`.
- `eat()`: il suono del cibo non saliva a ogni boccone. `SUONO_CIBO` aveva due note, ma `noteNumber()` ne legge una alla volta e con la lista tornava sempre a un do. Ora si usa solo la prima nota.
- Il chocobo nero non scade piu' mentre il gioco e' in pausa: la scadenza viene spostata in avanti della durata della pausa.
- Il suono del record non viene piu' coperto dalla melodia del game over.

---

## Impostazioni

| Nome | Valore | Cosa fa |
|---|---|---|
| `TITOLO` | 'MIDGARSORMR' | il titolo |
| `FONT` | 'Cinzel' | il font (serve internet) |
| `GRANDEZZA_FONT` | 0,85 | grandezza del testo |
| `VELOCITA` | 10 | caselle al secondo |
| `ACCELERA` | 0,1 | caselle al secondo in piu' a ogni cibo |
| `LUNGHEZZA_INIZIALE` | 2 | pezzi all'inizio |
| `CRESCITA` | 1 | pezzi in piu' a ogni cibo |
| `MURI_ATTIVI` | false | false = i bordi sono aperti |
| `NUMERO_CIBI` | 3 | chocobo insieme sullo schermo |
| `PUNTI_CIBO` | 100 | punti di un chocobo normale |
| `PUNTI_ORO` | 500 | punti del chocobo nero |
| `DURATA_ORO` | 5 | secondi prima che sparisca |
| `ORO_OGNI` | 5 | ogni quanti chocobo compare |
| `GRANDEZZA_ORO` | 2 | grandezza del chocobo nero (1 = uguale) |
| `COLORI_CHOCOBO` | | i colori dei chocobo normali |
| `COLORE_ORO` | '#17171F' | il nero del chocobo speciale |
| `COLORI_SQUAME` | | i toni di verde del corpo |
| `LIVELLO_ACQUA` | 0,43 | piu' alto = piu' acqua |
| `LIVELLO_FANGO` | 0,58 | piu' basso = piu' fango |
| `QUANTITA_ERBA` | 350 | ciuffi d'erba |
| `COPERTURA_ACQUA` | 0,6 | quanto si vede sott'acqua (0-1) |
| `COLORE_FINESTRA_ALTO` / `_BASSO` | | i due blu della finestra |
| `LIVELLI_FINESTRA` | 0 | 0 = sfumatura liscia, 4 o 6 = a gradini |
| `VOLUME` | 1 | effetti sonori |
| `MUSICA_ATTIVA` | true | false = niente musica |
| `VOLUME_MUSICA` | 1 | volume della musica |
| `MUSICA_PASSO` | 330 | millisecondi per passo (piu' alto = piu' lenta) |
| `TASTI_PAUSA` | [16] | il tasto P |
| `VERSIONE` | '1.1' | il numero scritto nel menu principale |
| `DIFFICOLTA` | | le tre difficolta' e il loro fattore (0,7 / 1 / 1,3) |
| `CACTUAR_OGNI` | 3 | ogni quanti chocobo compare un kyactus |
| `CACTUAR_MAX` | 3 | kyactus insieme nel campo |
| `CACTUAR_DANNO` | 1 | pezzi di coda persi toccandone uno |
