# Calendario delle Feste & Impegni (Dicembre 2026 – Gennaio 2027)

Web app statica per consultare gli impegni, gli appuntamenti in famiglia, le cene con gli amici e i promemoria durante il periodo natalizio.

## Come consultarlo

* **Agenda cronologica:** gli eventi sono ordinati per data e fascia oraria (inclusi gli appuntamenti segnati come *Tutto il giorno*).
* **Categorie:** ogni impegno è classificato per ambito per facilitarne la lettura:
  * **Famiglia:** pranzi, cene, visite e impegni domestici.
  * **Coppia:** serate e appuntamenti dedicati.
  * **Amici:** cene, aperitivi e feste.
  * **Sport:** uscite in bici e allenamenti.
  * **Promemoria:** scadenze, telefonate e auguri da fare.
  * **Lavoro:** trasferte e giornate lavorative.
* **Dettagli:** per ciascun evento sono indicati luogo e eventuali note operative (indirizzi, riferimenti telefonici o stato di conferma).

> **Nota:** alcuni appuntamenti contrassegnati come *"Da confermare"* o *"Da organizzare"* potrebbero subire variazioni di orario o luogo.

---

## Struttura del progetto

* `index.html` — Interfaccia principale della web app.
* `eventi.json` — Database degli appuntamenti in formato JSON.

### Formato degli eventi (`eventi.json`)

Ogni voce nel file JSON segue questa struttura:

```json
{
  "data": "YYYY-MM-DD",
  "orario": "HH:MM – HH:MM oppure Tutto il giorno",
  "titolo": "Descrizione breve dell'impegno",
  "luogo": "Indirizzo o località (opzionale)",
  "note": "Dettagli aggiuntivi (opzionale)",
  "categoria": "famiglia | coppia | amici | sport | promemoria | lavoro"
}
