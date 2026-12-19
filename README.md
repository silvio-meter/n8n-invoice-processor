# Invoice Processor for Small Businesses (n8n)

> Part of my broader [n8n Automation Portfolio (8 production-grade workflows)](https://github.com/silvio-meter/n8n-portfolio).

A self-hosted n8n workflow that processes incoming supplier invoices from a Gmail label. It extracts the key fields from each PDF, archives the renamed file on Google Drive, logs a row in Google Sheets, and emails the owner only when a document needs manual review.

Nothing is posted to the accounting system automatically. Rows marked `ZA PROVJERU` stay in the sheet for a person to check.

## How it works

1. **Gmail Trigger** watches the mailbox label `Ulazni racuni` and downloads attachments. Create that label in Gmail and apply it to invoice emails (a Gmail filter can do this for you).
2. **Izdvoji PDF privitke** keeps only PDF attachments and splits them into one item per file. Other attachment types are ignored.
3. **Izvuci tekst iz PDF-a** (`Extract From File`, operation `pdf`) reads the text of the invoice.
4. **Izvuci polja racuna** (Basic LLM Chain + xAI Grok + Structured Output Parser) returns clean JSON with these fields: `dobavljac`, `oib_dobavljaca`, `broj_racuna`, `datum_izdavanja`, `datum_dospijeca`, `osnovica_eur`, `pdv_eur`, `ukupno_eur`, `iban`, `poziv_na_broj`. If a field is missing, the model should return an empty string (or `null` for an amount), not a guess.
5. **Validacija i naziv** checks required fields, an 11-digit OIB, and that `osnovica + pdv` equals `ukupno` within 0.02 EUR. It sets `status_provjere` to `OK` or `ZA PROVJERU` (with `napomena`) and builds a file name in the form `YYYY-MM-DD_Dobavljac_BrojRacuna.pdf`.
6. **Potrazi mjesecnu mapu** looks under the Drive folder `Ulazni racuni` for a subfolder named `YYYY-MM` (from the invoice issue date). If it is missing, **Izradi mjesecnu mapu** creates it.
7. **Spremi PDF na Drive** uploads the renamed PDF into `Ulazni racuni / YYYY-MM`.
8. **Upisi u tablicu** appends one row to the Google Sheet tab `Racuni`, including all extracted fields, the Drive PDF link, `status_provjere` and `napomena`.
9. **Treba li provjera?** If the status is `ZA PROVJERU`, **Obavijest za provjeru** sends a short internal Gmail message. Invoices with status `OK` only appear in Drive and in the sheet.

## Sample data

The files in `samples/` are clearly fictional and labelled `PRIMJER / TESTNI PODACI`. They are not real invoices. The company names, OIB numbers and IBAN values are placeholders and must not be used in bookkeeping.

- `samples/primjer-01-uredan-racun.pdf`: a complete invoice from `PRIMJER UREDSKI MATERIJAL d.o.o.`. Validation should return `OK`.
- `samples/primjer-02-za-provjeru.pdf`: an invoice from `PRIMJER SERVIS OPREME d.o.o.` with no due date and a 1.00 EUR total that does not match the net + VAT sum. Validation should return `ZA PROVJERU`.
- `samples/primjer-izlaza.csv`: the two rows the workflow should write for those PDFs.

## Run it yourself

1. Start n8n with Docker:
   ```
   docker run -d --name n8n -p 5678:5678 -e GENERIC_TIMEZONE=Europe/Zagreb -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Open http://localhost:5678 and import `workflow.json`.
3. Add your own credentials and replace the placeholders:
   - Gmail OAuth account (used by the trigger and the review email).
   - xAI API key (or change the chat model node if you use a different LLM).
   - Google Drive OAuth account. Create a Drive folder named `Ulazni racuni` and put its folder ID in `YOUR_ULAZNI_RACUNI_FOLDER_ID` (in **Potrazi mjesecnu mapu** and **Izradi mjesecnu mapu**).
   - Google Sheets OAuth account. Create a spreadsheet with a tab named `Racuni` and the header row: `datum_unosa, dobavljac, oib_dobavljaca, broj_racuna, datum_izdavanja, datum_dospijeca, osnovica_eur, pdv_eur, ukupno_eur, iban, poziv_na_broj, naziv_datoteke, link_pdf, status_provjere, napomena, izvorni_email, predmet_emaila`. Put the spreadsheet ID in `YOUR_GOOGLE_SHEET_ID`.
   - Put your own review address in `YOUR_REVIEW_EMAIL` in **Obavijest za provjeru**.
4. In Gmail, create the label `Ulazni racuni`. You can also pick that label in the trigger after the Gmail credential is connected.
5. Click **Execute workflow** and send a test email to the connected mailbox, with one of the sample PDFs attached and the `Ulazni racuni` label applied. For a faster check of the validation step only, pin the JSON from `samples/primjer-izlaza.csv` (or the extracted fields) on **Validacija i naziv**.

## Tools

n8n (self-hosted, Docker), Gmail Trigger, Extract From File, xAI Grok, Structured Output Parser, Code nodes, Google Drive, Google Sheets, If logic.

## Author

Silvio Meter, LOGOSOM, Osijek, Croatia. [LinkedIn](https://www.linkedin.com/in/silviometer/)
