Dear Community,

Ever wondered where a DOS program begins—or what the bytes in a Windows executable mean? 💾

Meet **HexDesk**, a Hiew-inspired binary workbench that runs in your browser. Drop in a file, jump to its entry point, and switch between machine instructions and raw bytes. Your files stay on your device: nothing is uploaded, executed, or modified.

🎁 **WHAT’S INSIDE:**

🔍 **Interactive Disassembly** — Read common 16-, 32-, and 64-bit x86 instructions, follow branch targets marked `↗`, and use **Back** to return.  
🔢 **Hex Dump** — View 16 bytes per row alongside their ASCII representation to spot strings and inspect headers.  
🗺️ **Region Map** — Jump to a PE section such as `.text` or navigate directly to a hexadecimal file offset.  
📑 **Multiple Tabs** — Keep a DOS `.COM` file, an MZ executable, and a Windows PE file open with independent views and navigation histories.  
🎨 **Two Palettes** — Choose the dark **Workbench** palette or switch to **DOS blue** for the classic Hiew look.

📂 **OPENING FILES IS SIMPLE:**

✓ Click **Open files** or drag one or more binaries into the workbench.  
✓ Select **Entry point** to jump to the program’s starting instruction when available.  
✓ Leave tabs open to resume after a reload when browser storage is available. Closing a tab removes its cached copy, not the original file.

🖥️ **TECHNICAL HIGHLIGHTS:**

✓ Pure HTML, CSS, and JavaScript—no installation or external dependencies.  
✓ A file inspector and region sidebar on desktop, with a compact region selector on mobile.  
✓ IndexedDB caches file contents locally; `localStorage` remembers your preferences and tab positions.  
✓ The partial x86 decoder stops at unsupported instructions instead of guessing. Switch to **Hex dump** to inspect the bytes at that offset.

🎯 **PERFECT FOR:**

• Retrocomputing enthusiasts revisiting DOS programs  
• Students connecting assembly instructions to their byte encodings  
• Developers exploring executable headers, sections, and entry points  

⌨️ **KEYBOARD SHORTCUTS:**

`G` → Focus the hexadecimal file-offset field  
`V` → Toggle disassembly and hex views for an x86 file  
`Alt` + `←` → Go back in the current tab  

🔗 **Try HexDesk: https://hexdesk.github.io/**

**P.S.** For a first look, open a DOS `.COM` file in **DOS blue** and press `V`. The file offset stays the same, so you can compare an instruction with the exact bytes that encode it. 💾

#HexDesk #Retrocomputing #Disassembly #HexViewer #WebDevelopment
