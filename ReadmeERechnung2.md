# E-Rechnung

E-Rechnung is a single-page web app for German e-invoicing. You can:

- create XRechnung invoices for other German businesses
- turn them into readable PDFs with the XML embedded inside (ZUGFeRD style)
- receive and check incoming XML files or ZUGFeRD PDFs
- keep the original files unchanged for the legally required eight years

The app is built for the business e-invoicing rules that start on 1 January 2027. It pays special attention to farms that are paid through credit notes their buyers write (self-billing).

## Demo

🧾 **Live demo:** [erechnungj.github.io](https://erechnungj.github.io)

🥛 **Try it instantly:** Open **Empfangen** (Receive) and load the sample milk-payment credit note from a dairy. Archive it, then open it under **Belege** (Documents) and select **ZUGFeRD-PDF**.

## Features

### 📊 Visual Elements

- **Dashboard countdown:** a live countdown to the next deadline (1 January 2027, then 1 January 2028). A progress ring shows how much of the year has passed.
- **Turnover status:** a message that reads your 2026 turnover and tells you whether e-invoicing is required for you from 2027 or from 2028.
- **Summary tiles:** outgoing documents, incoming documents, total volume and the latest archive date.
- **Info cards** explaining the key rules:
  - the XML wins over the PDF
  - files are kept 8 years unchanged
  - credit notes for farms
  - the move away from OCR (scanning PDFs for amounts)
- **Printable invoice view** built directly from the XML.
- **XML viewer** with syntax highlighting, so you can inspect the original file.
- **Generated PDF invoice (A4).** It contains the logo, document type and number, dates, both parties and a table of line items. It also shows VAT per rate, the grand total, bank details, notes and page numbers.

### 🎮 Interactive Features

**Create**
- Issue an invoice (type 380), a self-billed credit note (type 389) or a correction (type 381).
- Units for line items: pieces, kg, t, l, hours, days, ha, m² and lump sum.
- VAT rates: 19%, 7% or 0%.
- Net amounts, VAT per rate and the grand total update as you type.

**Required-field check**

A live checklist flags:
- a missing VAT ID or an invalid IBAN
- a missing email address
- a missing seller contact phone (XRechnung rule BR-DE-2)
- incomplete addresses
- duplicate document numbers
- incomplete line items

**Self-billing (type 389)**
- The seller and buyer swap automatically.
- The buyer (for example a dairy) issues the document. The farm's VAT ID and IBAN are used for payment.
- The note "Gutschrift", required by German VAT law, is added automatically.

**Send**
- Creates the XRechnung XML, archives it and downloads the file.
- Opens a pre-filled email to the recipient.
- Optionally creates the ZUGFeRD PDF at the same time (checkbox next to the action buttons).

**ZUGFeRD PDF**
- Creates a readable PDF with the XRechnung XML embedded inside.
- Available as a button in **Erstellen** (Create), for the current draft.
- Also available in the document dialog, for any archived invoice, incoming or outgoing.
- The PDF view is always built from the XML, so the two can never disagree.

**Receive**
- Drag and drop an XML file or a ZUGFeRD/Factur-X PDF. PDFs created by this app work too.
- The app pulls the embedded XML out of the PDF and checks line totals, VAT per rate, the grand total, required data and the profile.

**Archive**
- Stores the original file byte for byte, with a SHA-256 fingerprint and a retention date.
- **Verify integrity** recalculates the fingerprint at any time.
- Deletion is blocked during the retention period.

**Business partners:** add, edit and delete partners. Each partner has a default buyer reference (Leitweg-ID).

**Backup:** export and import all data as JSON, or reset everything.

### 🌐 Languages

Switch between **German (DE, default)**, **English (EN)** and **Ukrainian (UA)**. The navigation, forms, checks, messages, invoice preview, page description and PDF labels all switch at once, and your data is kept.

The generated XML text always stays in German, because the files go to German businesses. This includes "Gutschrift" and the payment terms. The PDF uses the language you have selected in the app.

### 💾 State Persistence

All data stays in the browser's local storage under the key `einvoice.state.v1`. This includes:

- company details and business partners
- invoice drafts
- archived documents, with their original files and fingerprints
- the document counter
- the language setting
- the "also create PDF when sending" setting

Drafts are saved automatically on every keystroke.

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
| `Esc` | Close the open dialog |

All forms, buttons and tabs can be reached with standard keyboard navigation (`Tab`, `Enter`, `Space`).

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/erechnungj/erechnungj.github.io.git
   ```
2. Open `index.html` in your browser.

You don't need a build step, a package install or a server. Everything is in a single file. Fingerprints also work when the file is opened directly from your computer (`file://`), thanks to a built-in fallback.

PDF export loads **pdfmake** from the jsDelivr CDN, so it needs an internet connection. All other features work offline. If the library can't be loaded, the app shows a clear message.

## Usage

1. Open **Einstellungen** (Settings). Enter your company details, VAT ID, IBAN, contact phone and total 2026 turnover.
2. Add your business partners, or use the demo partners.
3. Open **Erstellen** (Create), choose a document type and partner, and add line items.
4. Optional: select **ZUGFeRD-PDF** to preview the PDF version.
5. Once the checklist shows everything is complete, select **Senden** (Send). Attach the downloaded XML to the email that opens. If the PDF checkbox is ticked, you can attach the PDF instead.
6. Use **Empfangen** (Receive) to import incoming e-invoices, then select **Unverändert archivieren** (Archive unchanged).
7. Open any document under **Belege** (Documents) to view, print, download, verify or export it as a ZUGFeRD PDF.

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
| PDFs created by this app | PDF with embedded XRechnung CII | Can be imported again and checked |

A plain PDF without embedded XML is rejected, because it is not an e-invoice.

### Generated XML

The app creates **XRechnung 3.0** files in CII syntax that follow **EN 16931**. They include:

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
| Embedded file | `xrechnung.xml` (XRechnung profile) or `factur-x.xml` (EN 16931 profile) |
| Relationship | `/AFRelationship /Alternative`, linked from the document catalog (`/AF`) and the `/EmbeddedFiles` name tree |
| MIME type | `text/xml` |
| XMP metadata | Factur-X extension schema (`fx:DocumentType`, `fx:DocumentFileName`, `fx:Version`, `fx:ConformanceLevel`) |
| Visible note | States that the embedded XML is legally binding and wins if the two differ |

### Retention

Each archived document is kept until 31 December of the issue year plus eight years. For example, an invoice dated 2027 is kept until 31.12.2035. The fingerprint is calculated from the exact original bytes, so even a one-character change is detected.

The XML stays the archived original. Generated PDFs are copies for reading and are not stored in the archive.

## Limitations

- **No direct sending.** Browsers can't attach files to emails automatically. For automated delivery, connect a Peppol access point or an email backend.
- **Not an audit-proof archive.** Browser storage isn't a GoBD-compliant archive, the type German tax law requires. Download the originals regularly and store them in your archive system.
- **PDF is not validated PDF/A-3.**
  - The PDF follows the ZUGFeRD hybrid structure, but has no ICC OutputIntent (the color profile PDF/A requires).
  - It uses an incremental update.
  - For these reasons it does not claim PDF/A conformance (`pdfaid`).
  - If a recipient requires strict ZUGFeRD/PDF/A-3, send the XRechnung XML, which is the legal original.
- **PDF export needs internet** to load pdfmake from the CDN.
- **Run the official validator.** Check generated files with the official KoSIT validator before using them in production.
- **Not yet supported:** discounts and surcharges, partial invoices, and VAT rates other than 19, 7 and 0%.
- **File size.** Files larger than 1.5 MB are archived as their extracted XML only, because local storage has limited space.
- **Not tax advice.** Check your obligations with a tax advisor.

## Technologies

- **HTML5 and inline SVG** for the layout, icons, logo, favicon and countdown ring
- **CSS Grid, Flexbox, media queries, `position: sticky`, safe-area insets and custom properties** for the desktop, portrait and landscape layouts
- **Vanilla JavaScript** for the interface, VAT calculations and the required-field checks
- **[pdfmake](https://pdfmake.github.io/docs/) 0.2.10** (via jsDelivr) for creating the PDF, including the bundled Roboto fonts with Cyrillic support
- **Custom incremental PDF writer** for embedding the XML, the file reference and the XMP metadata
- **DOMParser** to read CII and UBL invoices
- **Compression Streams API** to pull embedded XML out of ZUGFeRD PDFs
- **Web Crypto API** (with a pure-JavaScript fallback) for SHA-256 fingerprints
- **Local Storage, Blob and File APIs** for saving data, downloads, drag and drop, and backups

## Author

Yuliya Kolesnikova

## License

MIT
