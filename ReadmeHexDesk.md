# HexDesk

HexDesk is a read-only, Hiew-inspired workbench for inspecting executables, raw bytes, and UTF-8 documents in your browser. Switch between **Disassembly**, **Hex dump**, and **Text** without losing your place: all three views use the same file byte offset. Files stay on your device and are never uploaded, executed, or modified.

## Demo

[Live Demo](https://hexdesk.github.io/)

## Features

### UTF-8 and Text View

- Read UTF-8 documents with tabs and line breaks preserved. Toggle **Wrap** to fit long lines to the window or scroll horizontally.
- Common text files such as `.txt`, `.md`, `.log`, `.csv`, and `.json` open in Text view automatically. Files with a UTF-8 byte order mark (BOM) also open in Text view, with the leading BOM omitted from the display.
- Browse text in pages of approximately 8 KiB without splitting a valid UTF-8 character or a CRLF line ending between pages.
- Jump to any byte offset. If it falls inside a multibyte character, Text view displays the whole character while retaining the requested offset for a switch back to Hex dump.

### Hex Dump

- Inspect 16 bytes per row alongside file offsets, mapped addresses, and a **UTF-8** or **ASCII** preview.
- In UTF-8 preview, a character appears at its first byte, even if its remaining bytes fall on the next row. A `·` marks a continuation or nonprinting byte; `�` marks invalid UTF-8.
- Switch to ASCII preview for a byte-by-byte display of printable ASCII characters. Other bytes appear as `·`.

For example, the Ukrainian letter `Ч` is stored as `D0 A7`. **UTF-8 preview** shows `Ч·`, **ASCII preview** shows `··`, and **Text** shows `Ч`.

### Executable Inspection

- Open DOS `.COM` and MZ executables, Windows PE32 and PE32+ files, and raw binaries.
- Inspect the file format, machine type, length, and entry-point file offset. Use the region map to jump to PE headers, sections, or the DOS load image.
- Decode common 16-, 32-, and 64-bit x86 instructions. Follow branch and call targets marked `↗`, then use **Back** to return.
- Override the instruction mode when inspecting raw code without an executable header. PE files for unsupported architectures remain available in Hex dump and Text views.

> **Decoder scope:** HexDesk includes a partial x86 decoder. It stops at unsupported or truncated encodings instead of guessing the next instruction boundary. Switch to Hex dump to inspect the bytes, or jump to a known instruction offset.

### Customizable Settings

- **Palette** — Choose **Workbench** or **DOS blue**.
- **Font size** — Set the listing and text font to 12, 13, 14, 16, or 18 pixels.
- **Hex preview and text wrapping** — Choose UTF-8 or ASCII in Hex dump and toggle wrapping in Text. Both preferences apply across tabs and are saved automatically.

### Tabs and State Persistence

- Open multiple files using the file picker or drag and drop. Each tab keeps its own view, byte offset, instruction mode, scroll position, and recent navigation history.
- Session metadata and preferences are stored in `localStorage`. File contents are cached in IndexedDB so tabs can reopen after a reload.
- Closing a tab asks for confirmation and removes its cached copy without changing the original file.
- If file caching is unavailable or full, the file can still be opened in memory, but it must be reopened after a reload.

### Responsive Design and Accessibility

- The desktop layout places the file inspector and region map beside the listing. On narrow screens, a region selector replaces the sidebar.
- Labeled controls, visible focus indicators, keyboard shortcuts, and custom dialogs support keyboard navigation.
- File contents are rendered as text, not HTML. Opening an HTML document in Text view displays its source rather than running it.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/hexdesk/hexdesk.github.io.git
   cd hexdesk.github.io
   ```

2. Open `index.html` in a modern browser.

No build step, package installation, or external library is required.

> For reliable session restoration, use the same browser and origin each time, such as the live demo or a consistent `localhost` URL. Storage behavior can vary when opening `index.html` directly. Clearing site data removes cached files and preferences.

## Usage

1. **Open a file:** Click **Open files** or drop files onto the workbench.
2. **Choose a view:** Select **Text** to read a document, **Hex dump** to compare characters with their bytes, or **Disassembly** to inspect x86 instructions.
3. **Jump to a location:** Enter a hexadecimal file offset such as `0x400` and click **Go**. The field accepts a **byte offset**, not a character index or virtual address. For executables, you can also select a region or click **Entry point** when available.
4. **Compare views:** Press `V` to cycle views at the current offset. Use **Next page** and **Previous page** to browse, or **Back** to return to a previous location.

| Shortcut | Action |
| --- | --- |
| `G` | Focus and select the hexadecimal file-offset field |
| `V` | Cycle through the views available for the current file |
| `Alt` + `←` | Go back in the current tab’s navigation history |

## Technologies

- HTML5 and CSS Grid/Flexbox for the responsive workbench
- JavaScript, `Uint8Array`, `DataView`, and `BigInt` for binary parsing and address handling
- `TextDecoder` for UTF-8 text pages and byte-level UTF-8 validation for the hex preview
- File API and drag and drop for opening local files
- `localStorage` and IndexedDB for preferences and session restoration
- Native HTML `<dialog>` elements and an embedded SVG favicon

## License

MIT
