# Cosa scrivere, pagina per pagina

Note editoriali per completare il sito. Non serve sapere nulla di informatica: ogni
punto dice **cosa manca**, **dove si mette** e **chi lo può decidere**.

---

## 1. La comunità (pagina `comunita.html`)

Il testo oggi dice l'essenziale: l'IVE, gli anni torinesi, la partenza dei padri a
settembre 2025, la comunità laicale che continua. Restano da aggiungere:

- l'anno in cui i padri sono arrivati a Torino e chi li ha chiamati;
- i nomi di chi ha guidato la comunità e dei terziari storici (con il loro consenso);
- due o tre fatti concreti: la scuola parentale, i campi, le ordinazioni sacerdotali,
  i lavori in chiesa, le giornate di ritiro;
- come si diventa terziari oggi, senza i padri in diocesi: chi accompagna, dove si va;
- una foto di gruppo, se esiste.

Chi lo decide: il gruppo di coordinamento degli amici e dei terziari. Il testo si
scrive nella costante `COMUNITA` dentro `build.py`.

## 2. Orari (pagine `orari.html`, `adorazione.html`, home)

**Da sciogliere subito:** l'adorazione del venerdì risulta alle **8:00** sul poster
della chiesa e alle **9:00** sul calendario online. Va scelta una versione sola.

Poi vanno verificati, riga per riga, questi valori presi dalla tabella affissa:

| | Messa | Adorazione | Confessioni | Ufficio |
|---|---|---|---|---|
| Lunedì | — | — | — | — |
| Martedì | 18:30 | — | su appuntamento | Segreteria 17:00–18:00 |
| Mercoledì | 8:00 · 18:30 | 17:30 | 17:45–18:20 | Segreteria 17:00–18:00 · Don 19:15–20:00 |
| Giovedì | 8:00 · 18:30 | 17:30 | 17:45–18:20 | Don 11:00–12:30 · Segreteria 17:00–18:00 |
| Venerdì | 18:30 | 9:00–18:00 | 17:45–18:20 | Segreteria 17:00–18:00 |
| Sabato e vigilie | 18:30 | 17:30 | — | — |
| Domenica e feste | 10:30 · 18:30 | 17:30 | 17:45–18:20 | — |

Quando gli orari cambiano (estate, feste, lavori) vanno aggiornati in **quattro punti**
elencati nel `README.md`, altrimenti le pagine si contraddicono.

## 3. Foto

La copertina e la sezione «La patrona» mostrano la **Santa Casa di Loreto**, con la
didascalia giusta. Manca invece una fotografia della chiesa di via Baltimora. Servono:

- **una copertina** orizzontale della chiesa (navata o altare), almeno 2000 px di
  larghezza, senza persone riconoscibili;
- **tre o quattro scatti** della vita della comunità: adorazione, un incontro, i
  ragazzi del catechismo, la sagrestia, i lavori;
- **i volti solo con liberatoria** firmata; per i minori serve il consenso di entrambi
  i genitori. Senza liberatoria si fotografano le mani, le spalle, i dettagli.

Formato: JPG, lato lungo almeno 2000 px, sotto i 300 KB per foto.

## 4. Eventi (pagina `eventi.html`)

In cima stanno gli **appuntamenti fissi** (Adorazione, Messe, Confessioni), che non
scadono. Sotto, «Prossimi appuntamenti»: finché non c'è nulla in calendario mostra uno
stato vuoto con il rimando al canale WhatsApp. Le schede degli eventi svolti stanno in
«Appuntamenti passati» (`id="archivio"`).

La scheda della **processione della Madonna dell'8 dicembre 2026** è già in archivio
(locandina in `assets/img/processione-8-dicembre-2026.jpg`, PDF in
`assets/pdf/locandina-processione-8-dicembre-2026.pdf`): è la costante `PROCESS` in
`build.py`, usata solo da `eventi.html`. Anche «L'universo: caso o progetto?»
(13 novembre – 11 dicembre 2026) e le due locandine del Terzo Ordine a Montefiascone
sono in archivio.

Per un nuovo evento: rimettere la scheda in «Prossimi appuntamenti» (togliendo lo stato
vuoto) e, se è il caso, rimettere la barra `NOTICE` in home. Per ogni evento servono:
titolo, date, orario, luogo, una riga di descrizione, se serve iscrizione.

## 5. Newsletter e contatti

Il pulsante iscrive al gruppo Google «IVE a Torino – Newsletter della Comunità»
(`groups.google.com/g/iveatorino`). Nell'elenco «Ultimi numeri» ci sono i due invii
dell'8 novembre 2026: quando ne esce uno nuovo, si aggiorna quella lista (titolo e
data, due righe in `build.py`, costante `CONTATTI`).

Chi gestisce il gruppo può verificare che l'iscrizione via email
(`iveatorino+subscribe@googlegroups.com`) sia aperta anche a chi non ha un account
Google.

## 6. Privacy (pagina `privacy.html`)

È una bozza corretta ma da far validare: servono il titolare esatto del trattamento,
i tempi di conservazione dei dati della petizione e l'indicazione di un responsabile,
se c'è. Meglio farla leggere a chi segue le questioni legali della parrocchia o della
diocesi.

## 7. Cose che potrebbero esserci, e oggi non ci sono

- **La rivista**: la newsletter di novembre annuncia «Cristo in Tutto». Una pagina con
  i numeri in PDF (uno per uscita, con copertina e indice) darebbe senso alla voce
  «rivista» che oggi sul vecchio sito è vuota.
- **Il bollettino settimanale**, se esiste in PDF.
- **Come diventare volontari**: chi apre la chiesa, chi tiene l'adorazione, chi
  accoglie i ragazzi.
- **Le app della comunità** (`app.regeomaria.net`) sono già linkate nel piè di pagina:
  si potrebbe dedicare loro uno spazio, se servono a chi arriva sul sito.

---

## Promemoria per chi scrive

- Frasi corte, voce attiva, niente gergo ecclesiastico quando si può evitare.
- I numeri in cifre, gli orari sempre con i minuti (`18:30`, non `18.30`).
- Mai informazioni solo dentro un'immagine: la tabella degli orari in foto, per
  esempio, non si legge da telefono e Google non la capisce.
- Ogni immagine ha bisogno di una descrizione vera, non di «foto».
