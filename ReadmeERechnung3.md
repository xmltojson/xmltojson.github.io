# E-Rechnung

E-Rechnung is a single-page web app for German e-invoicing. You can:

- create XRechnung invoices for other German businesses
- turn them into readable PDFs with the XML embedded inside (ZUGFeRD style)
- receive and check incoming XML files or ZUGFeRD PDFs
- keep the original files unchanged for the legally required eight years

The app is built for the business e-invoicing rules that start on 1 January 2027. It pays special attention to farms that are paid through credit notes their buyers write (self-billing). The interface is available in five languages.

## Demo

🧾 **Live demo:** [erechnungj.github.io](https://erechnungj.github.io)

🥛 **Try it instantly:** Open **Empfangen** (Receive) and load the sample milk-payment credit note from a dairy. Archive it, then open it under **Belege** (Documents) and select **ZUGFeRD-PDF**.

## Features

### 📊 Visual Elements

- **Dashboard countdown:** a live countdown to the next deadline (1 January 2027, then 1 January 2028), with a progress ring.
- **Turnover status:** a message that reads your 2026 turnover and tells you whether you must issue e-invoices from 2027 or from 2028. It accepts common number formats, such as `950000`, `950.000,00` or `950,000.00`.
- **Summary tiles:** outgoing documents, incoming documents, total volume and the latest retention date.
- **Info cards** explaining the key rules:
  - the XML wins over the PDF
  - files are kept 8 years unchanged
  - credit notes for farms
  - the move away from OCR (scanning PDFs for amounts)
- **Printable invoice view** built directly from the XML.
- **XML viewer** with syntax highlighting, so you can inspect the original file.
- **Generated PDF invoice (A4).** It contains the logo, document type and number, dates, both parties and a table of line items. It also shows VAT per rate, the grand total, bank details, notes and page numbers.
- **Confirmation dialogs** in the app's own design, shown before you delete a partner or reset all data.

### 🎮 Interactive Features

**Create**
- Issue an invoice (type 380), a self-billed credit note (type 389) or a correction (type 381).
- Units for line items: pieces, kg, t, l, hours, days, ha, m² and lump sum.
- VAT rates: 19%, 7% or 0%.
- Net amounts, VAT per rate and the grand total update as you type.
- Preview the XML or the PDF before sending.

**Required-field check**

A live checklist flags:
- a missing or invalid seller VAT ID or IBAN
- a missing email address
- a missing seller contact phone (XRechnung rule BR-DE-2)
- incomplete addresses
- missing dates
- missing or duplicate document numbers
- incomplete line items

**Self-billing (type 389)**
- The seller and buyer swap automatically.
- The buyer (for example a dairy) issues the document. The farm's VAT ID and IBAN are used.
- The note "Gutschrift", required by German VAT law, is added automatically.

**Send**
- Creates the XRechnung XML, archives it and downloads the file.
- Opens a pre-filled email to the recipient. You attach the file yourself.
- Optionally creates the ZUGFeRD PDF at the same time (checkbox above the action buttons).
- If the browser storage is full, nothing is sent and your draft is kept.

**ZUGFeRD PDF**
- Creates a readable PDF with the XRechnung XML embedded inside.
- Available in **Erstellen** (Create) for the current draft, and in the document dialog for any archived invoice, incoming or outgoing.
- The PDF view is always built from the XML, so both show the same data.

**Receive**
- Drag and drop an XML file or a ZUGFeRD/Factur-X PDF, or tap to choose one. PDFs created by this app work too.
- The app pulls the embedded XML out of the PDF and checks line totals, VAT per rate, the grand total, required data and the profile.
- Files that are already archived are detected by their fingerprint.

**Archive**
- Stores the original file byte for byte, with a SHA-256 fingerprint and a retention date (see [Limitations](#limitations) for large files).
- **Verify integrity** recalculates the fingerprint at any time.
- Individual documents can't be deleted. Only a full reset removes them.

**Business partners:** add, edit and delete partners. Each partner has a default buyer reference (Leitweg-ID). Deleting a partner doesn't change archived documents.

**Backup:** export and import all data as JSON, or reset everything.

### 🌐 Languages

| Button | Language |
|--------|----------|
| `DE` | German (default) |
| `EN` | English |
| `UK` | Ukrainian |
| `FR` | French |
| `TR` | Turkish |

The navigation, forms, checks, messages, dialogs, invoice preview, page description and PDF labels all switch at once, and your data is kept. Dates, numbers and currency amounts follow the selected language.

Text that the app adds to the XML always stays in German, because the files go to German businesses. This includes "Gutschrift", the payment terms and the VAT exemption reason. Your own descriptions and notes are kept as you typed them. The PDF labels and the pre-filled email text use the language selected in the app.

### 💾 State Persistence

Your invoice data is saved in the browser's local storage under the key `einvoice.state.v1`. This includes:

- company details and business partners
- the current invoice draft
- archived documents, with their original files and fingerprints
- the document counter
- the language setting
- the "also create PDF when sending" setting

Drafts are saved automatically on every keystroke. An imported file is only saved once you archive it.

### 📱 Responsive Design

- **Desktop:** a sidebar navigation with full labels and a multi-column form layout.
- **Mobile portrait:**
  - a bottom tab bar that respects the iPhone home-bar area
  - line items stacked as cards
  - an action bar (Discard, XML, PDF, Send) that stays at the bottom of the screen
  - dialogs that slide up from the bottom
  - info cards you can swipe sideways
- **Mobile landscape:** a narrow icon-only side rail that leaves as much room as possible for content.

On narrow screens, the line items in the invoice preview turn into stacked cards with small labels, so you don't have to scroll sideways. On phones, input fields use 16px text to prevent iOS from zooming in, and long amounts wrap instead of overflowing.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Esc` | Close the open dialog, or cancel a confirmation |
| `Tab` / `Shift` + `Tab` | Move between the buttons of a confirmation dialog |

For destructive actions, **Cancel** is focused first to prevent accidental deletion. The confirmation animation is turned off if your system is set to reduce motion.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/erechnungj/erechnungj.github.io.git
   ```
2. Open `index.html` in your browser.

You don't need a build step, a package install or a server. The app's own code is in a single file. Fingerprints also work when the file is opened directly from your computer (`file://`), thanks to a built-in fallback.

PDF export loads **pdfmake** from the jsDelivr CDN, so it needs an internet connection. The other invoice features work offline once the page is open. If the library can't be loaded, the app shows a clear message.

## Usage

1. Open **Einstellungen** (Settings). Replace the demo company with your own details, including VAT ID, IBAN, contact phone and total 2026 turnover.
2. Add your business partners, or use the demo partners for testing.
3. Open **Erstellen** (Create), choose a document type and partner, and add line items.
4. Optional: select **ZUGFeRD-PDF** to preview the PDF version.
5. Once the checklist shows everything is complete, select **Senden** (Send). Attach the downloaded XML to the email that opens.
6. Use **Empfangen** (Receive) to import incoming e-invoices, then select **Unverändert archivieren** (Archive unchanged).
7. Open any document under **Belege** (Documents) to view, print, download, verify or export it as a ZUGFeRD PDF.
8. Export a backup regularly under **Einstellungen** (Settings).

### Document Types

| Code | Type | Issued by | Number prefix |
|------|------|-----------|---------------|
| `380` | Commercial invoice | Seller | `RE-YYYY-0001` |
| `389` | Self-billed credit note | Buyer, on the seller's behalf | `GS-YYYY-0001` |
| `381` | Credit note / correction | Seller | `KR-YYYY-0001` |

All three types share one counter. You can edit the suggested number before sending.

### Supported Import Formats

| Format | Syntax | Notes |
|--------|--------|-------|
| XRechnung | UN/CEFACT CII | Read and created by the app |
| XRechnung / Peppol | OASIS UBL 2.1 (Invoice, CreditNote) | Read and checked |
| ZUGFeRD 2.x / Factur-X | PDF/A-3 with embedded CII | The XML is pulled out of the PDF (compressed files need `DecompressionStream`) |
| PDFs created by this app | PDF with embedded XRechnung CII | Can be imported again and checked |

A plain PDF without embedded XML is rejected, because it is not an e-invoice.

### Generated XML

The app creates **XRechnung 3.0** files in CII syntax, designed to follow **EN 16931**. They include:

- Specification and business process identifiers
- Seller contact and electronic addresses (email)
- VAT IDs, delivery date, and payment terms with a due date
- SEPA credit transfer details (payment means code `58`, IBAN, and optionally BIC)
- A VAT breakdown per rate, with category `S`, or `E` with an exemption reason for 0%

### Generated PDF (ZUGFeRD Style)

The PDF is built in two steps:

1. **pdfmake** draws the readable invoice from the parsed XML.
2. The app appends an **incremental PDF update** that adds the XML and the matching metadata. The original pdfmake bytes are left unchanged.

| Part | Value |
|------|-------|
| Embedded file | `xrechnung.xml` (XRechnung profile), `factur-x.xml` (other CII profiles) or `invoice-ubl.xml` (UBL invoices) |
| Relationship | `/AFRelationship /Alternative` for CII or `/Data` for UBL, linked from the document catalog (`/AF`) and the `/EmbeddedFiles` name tree |
| MIME type | `text/xml` |
| XMP metadata | For CII: Factur-X extension schema (`fx:DocumentType`, `fx:DocumentFileName`, `fx:Version`, `fx:ConformanceLevel`) |
| Visible note | States that the embedded XML is legally binding and wins if the two differ |

### Retention

The retention date for each archived document is 31 December of the issue year plus eight years. For example, an invoice dated 2027 is kept until 31.12.2035. The fingerprint is calculated from the exact stored bytes, so even a one-character change is detected.

The XML stays the legal original. PDFs generated by the app are copies for reading and are not stored in the archive.

## Limitations

- **No direct sending.** The app can't attach files to emails automatically. For automated delivery, connect a Peppol access point or an email backend.
- **Not an audit-proof archive.** Browser storage isn't a GoBD-compliant archive, the type German tax law requires. Clearing your browser data or resetting the app deletes all documents. Download the originals regularly and store them in your archive system.
- **PDF is not validated PDF/A-3.**
  - The PDF follows the ZUGFeRD hybrid structure, but has no ICC OutputIntent (the color profile used for PDF/A).
  - It does not claim PDF/A conformance (`pdfaid`).
  - If a recipient requires strict ZUGFeRD/PDF/A-3, send the XRechnung XML, which is the legal original.
- **PDF export needs internet** to load pdfmake from the CDN.
- **Run the official validator.** The built-in checks don't replace it. Check generated files with the official KoSIT validator before using them in production.
- **Germany and euro only.** Created invoices use EUR, new partners are set to Germany, and the seller needs a German VAT ID (`DE` + 9 digits).
- **Corrections (381)** have no field for the original invoice. Mention its number in the note.
- **Not yet supported:** discounts and surcharges, partial invoices, and VAT rates other than 19, 7 and 0%.
- **File size.** Files larger than 1.5 MB are archived as their XML only, because local storage has limited space.
- **Not tax advice.** Check your obligations with a tax advisor.

## Technologies

- **HTML5 and inline SVG** for the layout, icons, logo, favicon and countdown ring
- **CSS Grid, Flexbox, media queries, `position: sticky`, safe-area insets and custom properties** for the desktop, portrait and landscape layouts
- **Vanilla JavaScript** for the interface, translations, VAT calculations and the required-field checks
- **Intl API** for dates, numbers and currency in each language
- **[pdfmake](https://pdfmake.github.io/docs/) 0.2.10** (via jsDelivr) for creating the PDF, including the bundled Roboto fonts
- **Custom incremental PDF writer** for embedding the XML, the file reference and the XMP metadata
- **DOMParser** to read CII and UBL invoices
- **Compression Streams API** to pull embedded XML out of ZUGFeRD PDFs
- **Web Crypto API** (with a pure-JavaScript fallback) for SHA-256 fingerprints
- **Local Storage, Blob and File APIs** for saving data, downloads, drag and drop, and backups

## Author

Yuliya Kolesnikova

ORCID: [0009-0000-6151-7415](https://orcid.org/0009-0000-6151-7415)

## License

MIT
