# E-Rechnung

E-Rechnung is a single-page web app for German e-invoicing. You can create XRechnung invoices for other German businesses, receive and check incoming XML or ZUGFeRD PDFs, and keep the original files unchanged for the legally required eight years. The app is built for the business e-invoicing rules that start on 1 January 2027, and it pays special attention to farms that are paid through credit notes their buyers write (self-billing).

## Demo

🧾 **Live demo:** [erechnungj.github.io](https://erechnungj.github.io)
🥛 **Try it instantly:** Open **Empfangen** (Receive) and load the sample dairy milk-payment credit note.

## Features

### 📊 Visual Elements

- A dashboard with a live countdown to the next deadline (1 January 2027, then 1 January 2028). A progress ring shows how much of the year has passed.
- A status message that reads your 2026 turnover and tells you whether e-invoicing is required for you from 2027 or from 2028.
- Summary tiles for outgoing documents, incoming documents, total volume, and the latest archive date. Info cards explain the key rules: the XML wins, files are kept 8 years unchanged, credit notes for farms, and the move away from OCR.
- A clean, printable invoice view built directly from the XML.
- An XML viewer with syntax highlighting, so you can inspect the original file.

### 🎮 Interactive Features

- **Create:** Issue an invoice (type 380), a self-billed credit note (type 389), or a correction (type 381). Line items support units such as pieces, kg, t, l, hours, days, ha, m², and lump sum, with VAT rates of 19%, 7%, or 0%. Net amounts, VAT per rate, and the grand total update as you type.
- **Required-field check:** A live checklist flags a missing VAT ID, an invalid IBAN, a missing email address, a missing seller contact phone (XRechnung rule BR-DE-2), incomplete addresses, duplicate document numbers, and incomplete line items.
- **Self-billing (type 389):** The seller and buyer swap automatically. The buyer (for example a dairy) issues the document, and the farm's VAT ID and IBAN are used for payment. The note "Gutschrift", required by German VAT law, is added automatically.
- **Send:** Creates the XRechnung XML, archives it, downloads the file, and opens a pre-filled email to the recipient.
- **Receive:** Drag and drop an XML file or a ZUGFeRD/Factur-X PDF. The app pulls the embedded XML out of the PDF and checks line totals, VAT per rate, the grand total, required data, and the profile.
- **Archive:** Stores the original file byte for byte, with a SHA-256 fingerprint and a retention date. **Verify integrity** recalculates the fingerprint at any time. Deletion is blocked during the retention period.
- **Business partners:** Add, edit, and delete partners, each with a default buyer reference (Leitweg-ID).
- **Backup:** Export and import all data as JSON, or reset everything.

### 🌐 Languages

Switch between **German (DE, default)**, **English (EN)**, and **Ukrainian (UA)**. The navigation, forms, checks, messages, invoice preview, and page description update together without losing your data. The generated XML text (such as "Gutschrift" and the payment terms) always stays in German, because the files go to German businesses.

### 💾 State Persistence

All data stays in the browser's local storage under the key `einvoice.state.v1`. This includes company details, business partners, invoice drafts, archived documents with their original files and fingerprints, the document counter, and the language setting. Drafts are saved automatically on every keystroke.

### 📱 Responsive Design

- **Desktop:** A sidebar navigation with full labels and a multi-column form layout.
- **Mobile portrait:** A bottom tab bar, and line items stacked as cards.
- **Mobile landscape:** A narrow icon-only side rail that leaves as much room as possible for content.

The invoice preview tables scroll sideways on narrow screens. Dialogs adjust to the height of the screen.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Esc` | Close the open dialog |

All forms, buttons, and tabs can be reached with standard keyboard navigation (`Tab`, `Enter`, `Space`).

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/erechnungj/erechnungj.github.io.git
   ```
2. Open `index.html` in your browser.

You don't need a build step, any packages, or a server. Everything is in a single file, and fingerprints also work when the file is opened directly from your computer (`file://`), thanks to a built-in fallback.

## Usage

1. Open **Einstellungen** (Settings). Enter your company details, VAT ID, IBAN, contact phone, and total 2026 turnover.
2. Add your business partners, or use the demo partners.
3. Open **Erstellen** (Create), choose a document type and partner, and add line items.
4. Once the checklist shows everything is complete, select **Senden** (Send) and attach the downloaded XML to the email that opens.
5. Use **Empfangen** (Receive) to import incoming e-invoices, then select **Unverändert archivieren** (Archive unchanged).
6. Open any document under **Belege** (Documents) to view, print, download, or verify it.

### Document Types

| Code | Type | Issued by | Number prefix |
|------|------|-----------|---------------|
| `380` | Commercial invoice | Seller | `RE-YYYY-0001` |
| `389` | Self-billed credit note | Buyer, on the seller's behalf | `GS-YYYY-0001` |
| `381` | Credit note / correction | Seller | `KR-YYYY-0001` |

### Supported Import Formats

| Format | Syntax | Notes |
|--------|--------|-------|
| XRechnung | UN/CEFACT CII | Read and created by the app |
| XRechnung / Peppol | OASIS UBL 2.1 (Invoice, CreditNote) | Read and checked |
| ZUGFeRD 2.x / Factur-X | PDF/A-3 with embedded CII | The XML is pulled out of the PDF (needs `DecompressionStream`) |

A plain PDF without embedded XML is rejected, because it is not an e-invoice.

### Generated XML

The app creates **XRechnung 3.0** files in CII syntax that follow **EN 16931**. They include:

- Specification and business process identifiers
- Seller contact and electronic addresses (email)
- VAT IDs, delivery date, and payment terms with a due date
- SEPA credit transfer details (payment means code `58`, IBAN, and optionally BIC)
- A VAT breakdown per rate, with category `S`, or `E` with an exemption reason for 0%

### Retention

Each archived document is kept until 31 December of the issue year plus eight years. For example, an invoice dated 2027 is kept until 31.12.2035. The fingerprint is calculated from the exact original bytes, so even a one-character change is detected.

## Limitations

- **No direct sending:** Browsers can't attach files to emails automatically. For automated delivery, connect a Peppol access point or an email backend.
- **Not an audit-proof archive:** Browser storage isn't a GoBD-compliant archive, the type German tax law requires. Download the originals regularly and store them in your archive system.
- **Run the official validator:** Check generated files with the official KoSIT validator before using them in production.
- **Not yet supported:** Discounts and surcharges, partial invoices, and VAT rates other than 19, 7, and 0%.
- **File size:** Files larger than 1.5 MB are archived as their extracted XML only, because local storage has limited space.
- **Not tax advice:** Check your obligations with a tax advisor.

## Technologies

- **HTML5 and inline SVG** for the layout, icons, logo, favicon, and countdown ring
- **CSS Grid, Flexbox, media queries, and custom properties** for the desktop, portrait, and landscape layouts
- **Vanilla JavaScript** for the interface, VAT calculations, and the required-field checks
- **DOMParser** to read CII and UBL invoices
- **Compression Streams API** to pull embedded XML out of ZUGFeRD PDFs
- **Web Crypto API** (with a pure-JavaScript fallback) for SHA-256 fingerprints
- **Local Storage, Blob, and File APIs** for saving data, downloads, drag and drop, and backups

## Author

Yuliya Kolesnikova

## License

MIT

---

The live demo link and the repository URL follow your other projects' pattern, but I made them up (`erechnungj.github.io`). Replace them with the real addresses before you publish.
