# HexDesk

HexDesk is a read-only, Hiew-inspired binary workbench for inspecting DOS executables and 32-bit and 64-bit Windows PE files in the browser. Open files side by side in tabs, switch between disassembly and hex views, and follow supported branches to their destinations. Files are processed locally: nothing is uploaded or executed.

## Demo

[Live Demo](https://hexdesk.github.io/)

## Features

### Executable Inspection

- Open DOS `.COM` files, DOS MZ executables, Windows PE32 and PE32+ files, and raw binaries.
- Inspect the file format, machine type, size, and entry-point file offset.
- Use the region map to jump to PE headers, sections, or the DOS load image.
- Compare file offsets with mapped addresses in the same listing. For DOS MZ files, the address column shows offsets relative to the load image.

### Disassembly and Hex Views

- Decode common 16-, 32-, and 64-bit x86 instructions, including arithmetic, shifts, calls, jumps, conditional moves, and sign- and zero-extending moves.
- Follow a linked branch or call target when its destination maps to bytes in the file.
- Switch to a 16-byte-wide hex dump with an ASCII column to inspect headers, strings, or data.
- Inspect PE files for unsupported machine types in hex view.

> **Decoder scope:** HexDesk includes a partial x86 decoder. An unsupported or truncated encoding stops the listing rather than guessing the next instruction boundary. Switch to **Hex dump** to inspect the bytes, or use **Go** to resume at a known instruction offset.

### Customizable Settings

- **Palette** — Choose **Workbench** for a dark desktop theme or **DOS blue** for a classic Hiew-style listing.
- **Listing font size** — Choose from 12, 13, 14, 16, or 18 pixels.
- **Instruction mode** — Override the detected bitness for the current tab, which is useful for raw binaries without an executable header.

### State Persistence

- Preferences, the active tab, and each tab’s view, bitness, file offset, scroll position, and recent navigation history are saved in `localStorage`.
- File contents are cached separately in IndexedDB so tabs can reopen after a reload.
- Closing a tab removes its cached copy without modifying the original file.
- If the file cache is unavailable or full, a file can still be inspected in memory, but it must be reopened after a reload.

### Responsive Design and Accessibility

- The desktop layout keeps the file inspector and region map beside the listing. On narrow screens, a compact region selector replaces the sidebar.
- Keyboard-accessible controls, visible focus indicators, and labeled inputs support navigation without a mouse.
- In-page dialogs handle settings, file errors, and close confirmations. Status messages report navigation and storage issues without interrupting inspection.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/hexdesk/hexdesk.github.io.git
   cd hexdesk.github.io
   ```

2. Open `index.html` in a modern browser.

No build step, package installation, or external library is required.

> For reliable session restoration, use the same browser and origin each time, such as the live demo or a consistent `localhost` URL. Storage behavior can vary when opening the HTML file directly. Clearing site data removes cached files and preferences.

## Usage

1. **Open a file:** Click **Open files** or drop one or more binaries onto the workbench. Each file opens in its own tab.
2. **Find a starting point:** Click **Entry point** when one is available, or select a region such as `.text` from the region map.
3. **Inspect the bytes:** Switch between **Disassembly** and **Hex dump**. To jump directly, enter a hexadecimal **file offset** such as `0x400` and click **Go**. This field takes an offset in the file, not a virtual address.
4. **Follow control flow:** Click a target marked `↗` to inspect its destination. Use **Back** to return. Use **Next page** and **Previous page** to move through the listing.
5. **Keep or discard a tab:** Leave it open to restore it on the next visit, or click **×** and confirm to remove it from the workspace.

| Shortcut | Action |
| --- | --- |
| `G` | Focus and select the hexadecimal file-offset field |
| `V` | Toggle disassembly and hex views for an x86 file |
| `Alt` + `←` | Go back in the current tab’s navigation history |

## Technologies

- HTML5 and CSS Grid/Flexbox for the responsive workbench
- JavaScript with `Uint8Array`, `DataView`, and `BigInt` for binary parsing and 64-bit addresses
- File API and drag-and-drop for opening local files
- `localStorage` for preferences and session metadata
- IndexedDB for cached file contents
- Native HTML `<dialog>` elements for custom popups
- Embedded SVG favicon

## License

MIT
