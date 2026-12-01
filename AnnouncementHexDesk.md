Dear Community,

Ever wondered how a single letter looks on disk? In UTF-8, the Ukrainian letter `Ч` takes two bytes: `D0 A7`. With **HexDesk**, you can read the letter in **Text**, press `V` to cycle views, and inspect those bytes in **Hex dump**—all at the same file offset. 🔍

**HexDesk** is a free, Hiew-inspired browser workbench for exploring text, raw data, and DOS and Windows executables. Files stay on your device: nothing is uploaded, executed, or modified.

🎁 **WHAT’S INSIDE:**

📖 **Text view** — Read UTF-8 documents with tabs and line breaks preserved. Turn wrapping on for prose or off for wide logs and tables.
🔢 **UTF-8 and ASCII hex previews** — See 16 bytes per row beside their character representation. UTF-8 characters decode correctly even when their bytes span two rows.
💾 **Interactive disassembly** — Inspect common 16-, 32-, and 64-bit x86 instructions. Follow a branch marked `↗`, then use **Back** to return.
🗺️**File inspector and region map** — Jump to an executable’s entry point, select a PE section, or go directly to a hexadecimal byte offset.
📁 **Restorable tabs** — Drop in several files and give each its own view and position. When browser storage is available, your tabs reopen after a reload.
🎨 **Two palettes** — Choose **Workbench** for a modern desktop layout or **DOS blue** for a classic Hiew-style listing.

⌨️ **KEYBOARD SHORTCUTS:**

`V` → Cycle through the available views  
`G` → Enter a hexadecimal file offset  
`Alt` + `←` → Return to the previous location  

🔗 **Open HexDesk: https://hexdesk.github.io/**

**P.S.** Try dropping in a `.txt` file containing `Ч`. In **Text**, you’ll see `Ч`. In the **UTF-8 hex preview**, you’ll see `Ч·`: the dot marks the letter’s second byte, not a second character.

#HexDesk #UTF8 #HexViewer #Retrocomputing #Disassembly
