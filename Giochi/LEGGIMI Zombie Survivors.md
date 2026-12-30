# ZOMBIE SURVIVORS

Note della patch · 30 dicembre 2026 · **Versione 1.3**

Survivors 2D a tema Resident Evil: sopravvivi alle ondate di zombie, raccogli le gocce di sangue e diventa più forte a ogni livello.
Il gioco è in `Giochi/Zombie Survivors.html` (Phaser 3 incorporato). Si apre con un doppio clic in Chrome, senza server e senza installazioni.

---

## Patch 1.3

### Novità

- **Numero di versione** in basso a sinistra nel menu principale (“VERSION 1.3”), solo lì. È **cliccabile**: apre la pagina PATCH 1.3 con le note della patch (le stesse di questa sezione, abbreviate), in un riquadro che scorre con la rotella del mouse e sta sopra a TORNA AL MENU.
- **Scelta dell'eroe prima della difficoltà**: GIOCA apre SCEGLI L'EROE, poi la difficoltà, poi parte la partita. Indietro: dalla difficoltà all'eroe, dall'eroe al menu. I pulsanti di ritorno non si attivano con INVIO: si torna indietro solo con BACKSPACE o col mouse.
- **Menu IMPOSTAZIONI** nel menu principale, con due sottomenu:
  - **AUDIO**: un cursore per gli **EFFETTI** e uno per la **MUSICA** (0-100%). Si trascinano col mouse; con le frecce sinistra/destra si cambia di 5 alla volta, INVIO sale di 10.
  - **SCHERMO**: schermo intero (sì/no) e scosse dello schermo (sì/no).
  - Le scelte restano salvate nel browser.
- **Menu RICONOSCIMENTI** nel menu principale: titoli di coda che scorrono dal basso verso l'alto, con ruoli e nomi (compreso il supporto morale).
- **Versi degli zombie**: il gemito ora ha quattro voci a caso (gemito, ringhio, rantolo, lamento), più un ringhio quando ti mordono e, ogni tanto, un grugnito quando li colpisci senza ucciderli. Nel menu sono muti.
- **Ranghi** da F a S++ in base ai punti della partita. Soglie (punti): D 1000, C 2500, B 6000, A 12000, S 22000, S+ 38000, S++ 60000. Sono stime, modificabili nella lista `RANGHI` del file. Il rango compare nel GAME OVER, nelle statistiche della partita e in una colonna RANGO nelle STATISTICHE del menu principale (rango del punteggio migliore per difficoltà).
- **Nuovo menu di GAME OVER**: titolo rosso che pulsa, scheda con il rango in grande e i dati (punti, tempo, zombie, livello, ondata, difficoltà), “NUOVO RECORD!” dorato che lampeggia.
- **Regole e Comandi** aggiornati, una riga per voce, in un riquadro più stretto e centrato; TORNA AL MENU sta in basso a destra.

### Modifiche ai menu

- Tutti i bottoni dei menu hanno la stessa grandezza (più piccoli di prima).
- Il menu principale ha sette voci: GIOCA, REGOLE, COMANDI, STATISTICHE, IMPOSTAZIONI, RICONOSCIMENTI, ESCI. Il logo è più piccolo e più in alto per non finire sotto ai bottoni.
- SCEGLI L'EROE: le descrizioni di Cristiano e Giuliana non spingono più il titolo fuori dal bordo; le icone non toccano TORNA AL MENU.

---

## Come si gioca

- Gli zombie arrivano dai bordi e ti inseguono.
- L'arma spara da sola al nemico più vicino: tu pensi solo a muoverti.
- Raccogli le gocce di sangue: a ogni livello scegli un potenziamento.
- Ogni zombie ucciso vale punti, e anche ogni secondo vivo.
- Evita le fiamme sul terreno: bruciano, poi si spengono.
- Se la vita finisce è game over.

| Tasto | Cosa fa |
|---|---|
| FRECCE o W A S D | muovi il personaggio |
| INVIO o SPAZIO | entri nel menu selezionato (anche per rigiocare) |
| MOUSE | scegli le voci dei menu |
| P | pausa e riprendi (anche con BACKSPACE, in pausa) |
| BACKSPACE | torni indietro nei menu (INVIO non torna indietro) |
| FRECCE SINISTRA/DESTRA | nelle impostazioni AUDIO, volume più basso o più alto |

---

## Patch 1.2 · 29 dicembre 2026 · Menu e correzioni

Sezioni sotto: prima le novità della patch 1.1 (personaggi e partita), poi questa (menu e correzioni).

---

## Patch 1.1 · Personaggi e partita

### Personaggi (quattro, tutti sbloccati)

Ognuno ha un'arma, una vita e uno stile di fuoco diversi (valori a difficoltà Normale).

| Personaggio | Arma | Vita | Come spara |
|---|---|---|---|
| **Cristiano Camporosso** | fucile | 12 | lento, colpo forte che perfora i nemici |
| **Giuliana Valentino** | mitragliatrice piccola | 9 | molti colpi deboli, un po' di dispersione |
| **Leone Chennedio** | pistola | 10 | equilibrata |
| **Chiara Camporosso** | lanciagranate | 7 | molto lento, molto forte, danno ad area (raggio 150) |

- **Giuliana** (nuova): capelli castano scuro, cappello militare blu con distintivo, divisa blu. La mitragliatrice ha un disegno suo (corta, con caricatore marrone).
- **Leone** (nuovo): divisa blu, capelli biondo scuro, pistola.
- **Chiara** (nuova): giacca rossa aperta con canottiera nera, jeans, piedi piccoli, capelli rosso scuro con coda lunga dietro e ciocche ai lati.
- **Cristiano** passa dalla pistola al fucile (lungo, calcio marrone).
- **Vista da dietro**: quando mirano verso l'alto, tutti i personaggi si vedono di schiena (per Chiara si vede la coda).
- **Bilanciamento**: vita e armi riequilibrate. Sono stime fatte a tavolino, non provate giocando a lungo.
- **Descrizioni**: restano solo arma e caratteristiche, in un elenco a pallini.

### Nuove cose nella partita

- **Fiamme sul terreno**: compaiono a caso, avvisano con un alone trasparente, fanno 1 di danno quando le tocchi e spariscono. Se nessuno le tocca si spengono da sole dopo 12 secondi (lampeggiano negli ultimi 2).
- **Granate** (lanciagranate): scoppiano a contatto o all'arrivo e colpiscono tutto nell'area.
- **Nemico gigante (Tyrant) rimosso**: tolti il nemico, il suo disegno e il suo suono.
- **Potenziamenti** con nomi più chiari: CADENZA ARMA MIGLIORATA, POTENZA ARMA MIGLIORATA, VELOCITÀ MIGLIORATA, VITA RECUPERATA.

### Menu (patch 1.2)

- Il gioco ora si chiama **Zombie Survivors**, con il logo ASCII art nel menu principale (il file si chiamava prima `Bahamut Quest.html`).
- **Sfondo pixel art** in tutte le pagine del menu iniziale (principale, difficoltà, personaggio, regole, comandi, statistiche): bosco distrutto con alberi bruciati, due città in fiamme ai lati, erba secca bruciacchiata ai lati del sentiero (che resta libero al centro). Le fiamme si muovono. In pausa e a fine partita lo sfondo non c'è.
- **Regole e Comandi** a elenco puntato, una riga per voce; i testi non escono più dal riquadro.
- I menu che si aprono dal principale sono **più grandi e centrati**, senza il logo.
- **Due punti prima dei numeri**: `PUNTI:`, `RECORD:`, `LIVELLO:`, `ONDATA:`, anche nelle statistiche.
- **Tasti**: ESC disattivato. SPAZIO e INVIO servono solo per entrare in un menu, non per tornare indietro. BACKSPACE in pausa riprende la partita.
- **Selezione**: tornando indietro da una pagina, la selezione ritorna sulla voce da cui eri partito. Il mouse cambia la selezione solo se si muove davvero.
- **Font** Special Elite, coerente con il tema horror.

---

### Correzioni (patch 1.2)

- Le scritte di Regole e Comandi uscivano dal riquadro: il font ora si adatta a larghezza e altezza.
- Tornando dalle pagine del menu la selezione finiva sempre su REGOLE: era colpa del mouse fermo sopra un bottone.
- Il logo ASCII era troppo grande e tagliato in alto: ora si adatta anche in altezza.
- Errore di caricamento con Chiara (un disegno usato prima di essere definito): corretto.
- Il link dell'hub (`Sito Hub/Kyrus.html`) ora punta a `Zombie Survivors.html`.

---

## Patch 1.0 · Da Bahamut Quest a Zombie Survivors

Confronto tra **Bahamut Quest** (la versione precedente, descritta più sotto) e il primo salvataggio di Zombie Survivors in git (29 dicembre 2026). Le patch 1.0, 1.1 e 1.2 sono una divisione fatta a posteriori per ordinare le note: non so in che ordine esatto siano state fatte le modifiche nelle varie chat.

### Cosa è rimasto uguale a Bahamut Quest

- Il motore Phaser 3 incorporato e l'idea di base: l'arma spara da sola al nemico più vicino, i nemici inseguono, le ondate crescono, le gemme (ora gocce di sangue) fanno salire di livello e l'upgrade arriva da solo a turno.
- Le sezioni con i valori da modificare in cima al file e i punti: ogni nemico ucciso vale punti e ogni secondo vivo vale 1.

### Tema e grafica

- **Tema Resident Evil**: i **kyactus** diventano **zombie** scheletrici e pallidi, con occhi che brillano e bocca aperta; ognuno nasce con una **variante a caso** (sesso, pelle, capelli, vestiti) e allunga le braccia verso l'eroe.
- **Nuovo eroe poliziotto** (stile S.T.A.R.S.) al posto del robottino grigio: 8 direzioni e 2 passi di camminata; da morto cade in avanti e resta a terra.
- **Sfondo**: una città di notte infestata, in pixel art vista dall'alto, al posto dello sfondo piatto.
- **Gocce di sangue** al posto delle gemme verdi.
- Il nemico gigante **Gyaptus** non c'è più (vedi patch 1.1).

### Audio

- Suoni **horror sintetizzati nel browser** (Web Audio) al posto delle note con onda a dente di sega di Bahamut Quest: gemiti, drone grave di sottofondo e un pianoforte stonato con lunghe pause. Nessun file audio.

### Menu e partita

- **Menu in HTML** sopra al gioco (GIOCA, REGOLE, COMANDI, ESCI) al posto delle scritte disegnate dentro il canvas di Bahamut Quest.
- **Quattro difficoltà**: FACILE, NORMALE, MANICOMIO, FOLLIA, che cambiano vita dell'eroe, velocità e resistenza degli zombie, frequenza dei gruppi, crescita delle ondate e moltiplicatore dei punti.
- **Record e statistiche** separati per ogni difficoltà.
- **Pausa** col tasto P (ferma tutto, con menu) e pausa automatica se cambi scheda o finestra. Bahamut Quest non aveva pausa.
- **Menu di GAME OVER** con le statistiche della partita.
- **Fiamme sul terreno** (poi rifinite nella 1.1) e scelta dell'eroe (in Bahamut Quest ce n'era uno solo).

### Come l'ho ricavato

Dal confronto del file di Bahamut Quest con la versione salvata in git il 29 dicembre 2026 (circa 1900 righe aggiunte). Non vedo i motivi delle scelte e le cose fatte e poi disfatte non lasciano traccia.

---

## Prima della 1.0 · Bahamut Quest

Il gioco nasce come **SCIAME** (`survivors.html`), l'esercizio del corso (Programmazione I, Lezione 3, Esercizio 2): un survivors con un robottino e uno sciame di bug, tutto in un solo file con le "10 MODIFICHE" da personalizzare. Diventa **Bahamut Quest** (`Bahamut Quest.html`, 16 novembre 2026, spostato in `Giochi/`) con queste differenze rispetto al file del corso:

- **Tema Final Fantasy**: titolo BAHAMUT QUEST (la scheda del browser dice SURVIVOR) e font Almendra SC, caricato da Google Fonts.
- **Nemici kyactus** (il Cactuar di Final Fantasy) al posto dei bug, più grandi, con braccia e gambe in corsa.
- **Il boss Gyaptus**: un kyactus gigante coi baffi che arriva all'ondata 8, una volta a partita; è più lento e ha 40 punti vita, fa 2 di danno e lascia 12 gemme.
- **Nuovo eroe**: un robottino più grande, grigio con gli occhi gialli.
- **Colori**: pavimento marrone con puntini gialli, colpi rosa, gemme verdi, scritte rosa; tavolozza colorata al posto del verde del corso.
- **Numeri cambiati**: eroe con 10 vite (prima 5) e velocità 250 (prima 200); fino a 200 nemici (prima 100), velocità 75, vita 3 e un punto vita in più ogni tre ondate; ondate ogni 25 secondi (prima 20); arma da 3 colpi al secondo (prima 2); gemme che si attirano da 100 pixel; primo livello con 5 gemme.
- **Suono** con onda a dente di sega (sawtooth) al posto del timbro del corso.
- Resta tutto il resto del gioco del corso: menu disegnato dentro il gioco, l'arma che spara da sola, gli upgrade a turno (ARMA PIÙ VELOCE, COLPI PIÙ FORTI, EROE PIÙ VELOCE, UN PUNTO VITA), il record salvato nel browser, nessuna pausa e una sola difficoltà.

---

## Cosa non è stato provato

Le verifiche fino alla patch 1.2 sono state fatte con Chrome senza finestra (caricamento senza errori e screenshot). Le novità della 1.3 sono state controllate solo leggendo il codice (nessuna prova nel browser): menu, cursori, schermo intero, versi degli zombie e soglie dei ranghi vanno provati a mano. Nessuna partita giocata a mano, nessun test dell'audio, e i valori di bilanciamento non sono stati messi alla prova giocando.
