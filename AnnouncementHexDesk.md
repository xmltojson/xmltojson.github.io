Dear Community,

Ever wondered what the first instruction in an old DOS program looks like? 💾

Meet **HexDesk**, a Hiew-inspired, read-only binary workbench that runs in your browser. Open an executable, jump to its entry point, and see the bytes behind each instruction. Your files stay on your device—nothing is uploaded or executed.

🎁 **WHAT’S INSIDE:**

💾 **DOS and Windows support** — Inspect DOS `.COM` and MZ executables, Windows PE32 and PE32+ files, and raw binaries.

🔍 **Interactive disassembly** — Read common 16-, 32-, and 64-bit x86 instructions. Click a target marked `↗` to follow a mapped branch or call, then use **Back** to return.

🔢 **Hex dump** — View 16 bytes per row alongside their printable characters. Separate columns distinguish a byte’s offset in the file from its mapped address.

🗺️ **File inspector and region map** — Check the machine type, jump to the entry point, or select a section such as `.text` to start exploring.

🎨 **Two palettes** — Choose **Workbench** for a modern dark interface or **DOS blue** for a classic Hiew look.

📂 **OPEN A FILE AND PICK UP WHERE YOU LEFT OFF:**

✓ Drag in several binaries to open each one in its own tab.  
✓ Reload to restore cached files and your place in each listing when browser storage is available.  
✓ Close a tab to remove its cached copy without changing the original file.

🖥️ **TECHNICAL HIGHLIGHTS:**

✓ Pure HTML, CSS, and JavaScript—no external dependencies or build step.  
✓ IndexedDB stores file contents locally; `localStorage` remembers settings and navigation.  
✓ The partial x86 decoder stops at unsupported instructions rather than guessing their length. Switch to **Hex dump** to inspect those bytes directly.

🎯 **PERFECT FOR:** Retrocomputing enthusiasts revisiting DOS programs, assembly learners matching instructions to bytes, and developers exploring executable formats.

⌨️ **KEYBOARD SHORTCUTS:**

`G` → Focus the hexadecimal file-offset field  
`V` → Toggle disassembly and hex views for an x86 file  
`Alt` + `←` → Go back in the current tab’s navigation history  

🔗 **[Try HexDesk in your browser](https://hexdesk.github.io/)**

Happy exploring! 💾

**P.S.** Open a DOS `.COM` file and compare the first row’s address columns. File offset `00000000` maps to load offset `00000100` because DOS reserves the first 256 bytes of the program’s segment for the Program Segment Prefix.

#HexDesk #RetroComputing #Disassembly #AssemblyLanguage #OpenSource
