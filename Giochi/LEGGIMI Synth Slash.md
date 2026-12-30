# SYNTH SLASH — Note di aggiornamento

Gioco ritmico 3D in stile synthwave: si tagliano i blocchi a tempo di musica con una katana, giocando col mouse (VR opzionale).
*Prima si chiamava Beat Slash.*

- **File:** `Giochi/Synth Slash.html` (un solo file, si apre nel browser)
- **Online:** https://workspace-ai-ashen.vercel.app
- **Versione attuale:** 1.5

---

## Patch 1.5

### Novità
- **Riconoscimenti come titoli di coda**: il testo scorre dal basso verso l'alto con ruoli in azzurro e nomi in giallo. Titolo della pagina: SYNTH SLASH.
- **Musica synthwave nei menu**: un loop in La minore a 96 battiti al minuto (cassa, rullante, hi-hat, basso, arpeggio, pad e melodia), fatto interamente col codice.
  - Suona in tutti i menu, ma non in pausa, game over, vittoria e partita.
  - Nella scelta del brano si abbassa per lasciare spazio all'anteprima.
- **Numero di versione** in basso a sinistra nel menu principale (“VERSION 1.5”) e nei titoli di coda.
- **Ranghi**: a fine partita, vinta o persa, i punti danno un rango da F a SSS (F, D, C, B, A, S, SS, SSS), con la lettera grande sopra la tabella dei risultati (brano, difficoltà, punti, record, blocchi tagliati e mancati, precisione). Il game over ha ora la stessa schermata dei risultati della vittoria, poi CONTINUA porta ai pulsanti. Soglie in punti: D 5.000, C 15.000, B 30.000, A 50.000, S 80.000, SS 110.000, SSS 140.000 (modificabili nella tabella RANGHI del file).
- **Game over come la vittoria**: prima la schermata dei risultati (rango e tabella con brano, difficoltà, punti, record, blocchi tagliati e mancati, precisione), poi CONTINUA porta ai pulsanti RIGIOCA, DIFFICOLTÀ e MENU PRINCIPALE.
- **Patch notes in gioco**: cliccando “VERSION 1.5” nel menu principale si apre la storia di tutte le patch (da Beat Slash alla 1.5), con barra di scorrimento neon. Backspace o INDIETRO per tornare.
- **Anteprima dei brani**: nella scelta del brano si sente un pezzo di quello selezionato (15 secondi, con dissolvenza).
- **Menu IMPOSTAZIONI** nel menu principale e nella pausa, con due sottomenu:
  - **AUDIO**: tre cursori separati: **EFFETTI**, **MUSICA** (canzoni e anteprime) e **MUSICA MENU**.
  - **SCHERMO**: schermo intero (sì/no) e quantità di particelle (poche / normali / molte).
  - Le scelte restano salvate nel browser.

### Modifiche
- **Titoli di coda**: Developed by Kyrus Productions, direzione, produzione, game design, programmazione, soundtrack, motore 3D, ringraziamenti speciali e supporto morale.
- **“Canzone” diventa “brano”** in tutti i testi (SCEGLI IL BRANO, BRANO FINITO!, regole, comandi).
- **HUD in partita**: i due punti prima dei numeri (PUNTI: 1200, COMBO: 5 x1, RECORD: 3400).
- **Pulsanti dei menu**: il rosa compare solo su quello davvero in scelta con mouse o frecce, mai su due insieme e mai appena si apre un menu. La prima freccia accende il pulsante già selezionato.
- **Pausa**: Backspace nel menu di pausa riprende la partita.

### Correzioni
- La **H di SLASH** nel titolo non è più tagliata (il corsivo sporgeva fuori dall'area colorata; ora c'è un po' di margine).
- Stesso difetto corretto negli altri titoli di pagina.

---

*Nota: le patch 1.0–1.4 sono un raggruppamento fatto a posteriori dalla cronologia del progetto e dal file originale del corso; l'ordine esatto delle singole modifiche può differire.*

## Patch 1.4 — Menu, tabelle e statistiche
- **Risultati a fine brano** in una schermata a parte (“BRANO FINITO!”) con tabella neon, poi il menu di vittoria.
- **REGOLE, COMANDI e STATISTICHE** diventano tabelle ben leggibili e centrate, anche dalla pausa.
- **STATISTICHE**: record per ogni difficoltà (nel colore del livello), partite giocate e vinte, blocchi tagliati e mancati, precisione.
- **Menu di pausa completo**: RIPRENDI, RICOMINCIA, REGOLE, COMANDI, STATISTICHE, MENU PRINCIPALE. Punti, combo e record in pausa si vedono solo in STATISTICHE.
- **ESC eliminato** ovunque: la pausa si fa con **P** o col **clic sinistro**, “indietro” nei menu con **Backspace** o il pulsante INDIETRO.
- **Cambio difficoltà** anche da game over e vittoria.

## Patch 1.3 — Ritmo e difficoltà ricalibrati
- **Blocchi a tempo**: la posizione dei blocchi segue il ritmo vero delle canzoni, ricavato dall'analisi dell'audio. “Do with clam” accelera da 119 a 122 battiti al minuto e adesso i blocchi la seguono.
- **Difficoltà ridisegnate**, ognuna con velocità, energia persa e ripresa, blocchi forti, diagonali e bersagli fermi diversi:

| Difficoltà | Colore | Blocchi al minuto (circa) |
|---|---|---|
| Facile | azzurro | 33–38 |
| Normale | giallo | 59–64 |
| Difficile | rosso | 73–84 |
| Estremo | viola | 93–106 |

- **Descrizione del livello** con i blocchi al minuto reali.

## Patch 1.2 — Bersagli speciali
- **Pallino giallo**: la lama va tenuta ferma sopra finché la barra si riempie. Vale il doppio, altrimenti conta come mancato.
- Provati e poi tolti dal gioco: bersagli da non colpire e bersagli a pressione prolungata.

## Patch 1.1 — Scelta della difficoltà
- **Schermata difficoltà** dopo la scelta del brano: FACILE, NORMALE, DIFFICILE, ESTREMO, ognuna col suo colore.
- Il nome del brano in partita ha il colore della difficoltà scelta.
- **Pausa col clic sinistro** del mouse (si riprende dal pulsante o con P).

---

## Versione 1.0 — Primo rilascio (Beat Slash → Synth Slash)
- Gioco 3D in stile synthwave con katana, suoni e musica.
- Menu principale: GIOCA, REGOLE, COMANDI, STATISTICHE, ESCI (ESCI porta al sito hub).
- Schede per la scelta del brano, con record.
- Due brani creati con Suno: **“Rice Inside the Egg”** e **“Do with clam”**.
- Blocchi anche in diagonale; una sola freccia per riga, tranne le coppie opposte.
- Menu di pausa, game over e vittoria.
- Titolo cambiato in **Synth Slash**, link nel sito hub aggiornato.
- Pubblicato su GitHub e Vercel.

---

## Comandi
| Tasto | Cosa fa |
|---|---|
| Mouse | muove la lama; uno scatto veloce taglia |
| Mouse fermo | lama ferma sul pallino giallo |
| Clic sinistro o **P** | pausa in partita |
| **Backspace** | indietro nei menu; riprende dal menu di pausa |
| Frecce | scelgono il pulsante (o scorrono i brani) |
| Invio | conferma |

## Note
- Per provare il gioco in locale: dalla cartella `Giochi` si esegue `python -m http.server` e apri `http://localhost:8000`.
- Con il doppio clic sul file (file://) il browser può bloccare il caricamento degli mp3.
- Credits: Kyrus Productions — Emanuele Maffei, Claudio Codice. Musica creata con Suno. Grafica 3D con Three.js.
