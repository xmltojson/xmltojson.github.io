# Analog Clock

A responsive analog clock that shows your device’s local time. A polished metal bezel, subtle glass reflections, and beveled hands give the clock a realistic finish. Choose from seven themes and switch between German, Ukrainian, and English.

![Analog Clock](screenshot.png)

## Demo

[Live Demo](https://analogclockj.github.io)

## Features

### Themes

| Theme | Appearance |
| --- | --- |
| **Midnight** | Deep blue dial with a coral second hand |
| **Ocean** | Teal dial with an aqua second hand |
| **Forest** | Woodland greens with warm copper accents |
| **Sunset** | Plum and terracotta with an orange second hand |
| **Lavender** | Soft violet tones with lilac accents |
| **Minimal** | Ivory dial, dark hands, and a red second hand |
| **Gold** | Warm bronze dial with a gold-tone bezel |

### Language Support

Use the **DE | UK | EN** switcher to select **Deutsch**, **Українська**, or **English**. The controls, theme names, dial inscription, date, and digital time update immediately. The language changes how the clock is displayed, not which time zone it shows.

### Customization Options

- Show Arabic numerals, switch to Roman numerals, or hide the numbers and keep only the tick marks.
- Choose a smooth sweep or a one-second tick. On first use, the clock defaults to ticking if your device requests reduced motion.
- Toggle the soft backlight around the bezel.
- Switch the digital readout between 12-hour and 24-hour time.

### Responsive Design

The SVG dial stays sharp as it scales. The clock and controls sit side by side on wide screens and stack vertically on narrow screens. All controls support keyboard navigation and visible focus indicators.

### Persistent Settings

Your language, theme, and display options are saved in `localStorage` and restored on reload. If browser storage is unavailable, the clock still works, but your preferences may not persist.

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/analogclockj/analogclockj.github.io.git
   cd analogclockj.github.io
   ```

2. Open `index.html` in a modern browser. No dependencies, build step, or web server are required. Keep `favicon.ico` beside `index.html` to display the browser tab icon.

## Usage

Select a language, then choose a colored circle under **Theme**. Use the **Display** buttons to adjust the clock:

| Control | What it does |
| --- | --- |
| **Numbers** | Shows or hides the dial numerals. |
| **Roman numerals** | Switches between Arabic and Roman numerals. Available when **Numbers** is on. |
| **Smooth sweep** | Switches the second hand between continuous movement and one-second ticks. |
| **Backlight** | Turns the glow around the clock case on or off. |
| **24-hour time** | Changes the digital time format without affecting the analog dial. |

## License

MIT License.

---

⏰ *Time is precious — make every second beautiful.*
