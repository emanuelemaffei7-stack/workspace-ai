# ZOMBIE SURVIVORS

Note della patch · 29 dicembre 2026

Survivors 2D a tema Resident Evil: sopravvivi alle ondate di zombie, raccogli le gocce di sangue e diventa più forte a ogni livello.
Il gioco è in `Giochi/Zombie Survivors.html` (Phaser 3 incorporato). Si apre con un doppio clic in Chrome, senza server e senza installazioni.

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
| BACKSPACE | torni indietro nei menu |

---

## Novità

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

### Menu

- Il gioco ora si chiama **Zombie Survivors**, con il logo ASCII art nel menu principale (il file si chiamava prima `Bahamut Quest.html`).
- **Sfondo pixel art** in tutte le pagine del menu iniziale (principale, difficoltà, personaggio, regole, comandi, statistiche): bosco distrutto con alberi bruciati, due città in fiamme ai lati, erba secca bruciacchiata ai lati del sentiero (che resta libero al centro). Le fiamme si muovono. In pausa e a fine partita lo sfondo non c'è.
- **Regole e Comandi** a elenco puntato, una riga per voce; i testi non escono più dal riquadro.
- I menu che si aprono dal principale sono **più grandi e centrati**, senza il logo.
- **Due punti prima dei numeri**: `PUNTI:`, `RECORD:`, `LIVELLO:`, `ONDATA:`, anche nelle statistiche.
- **Tasti**: ESC disattivato. SPAZIO e INVIO servono solo per entrare in un menu, non per tornare indietro. BACKSPACE in pausa riprende la partita.
- **Selezione**: tornando indietro da una pagina, la selezione ritorna sulla voce da cui eri partito. Il mouse cambia la selezione solo se si muove davvero.
- **Font** Special Elite, coerente con il tema horror.

---

## Correzioni

- Le scritte di Regole e Comandi uscivano dal riquadro: il font ora si adatta a larghezza e altezza.
- Tornando dalle pagine del menu la selezione finiva sempre su REGOLE: era colpa del mouse fermo sopra un bottone.
- Il logo ASCII era troppo grande e tagliato in alto: ora si adatta anche in altezza.
- Errore di caricamento con Chiara (un disegno usato prima di essere definito): corretto.
- Il link dell'hub (`Sito Hub/Kyrus.html`) ora punta a `Zombie Survivors.html`.

---

## Cosa non è stato provato

Tutte le verifiche sono state fatte con Chrome senza finestra (caricamento senza errori e screenshot). Nessuna partita giocata a mano, nessun test dell'audio, e i valori di bilanciamento non sono stati messi alla prova giocando.
