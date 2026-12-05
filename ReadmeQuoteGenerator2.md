# 💬 Quote Generator

**Stillframe** is a photographic quote journal with 50 inspirational quotes in **German, Ukrainian, and English**. Choose a landscape, discover a quote, and save the ones you want to revisit. German is the default; the **DE | UK | EN** switch changes the language without losing your place.

![Stillframe Quote Generator](https://img.shields.io/badge/Stillframe-Quote%20Generator-28543f?style=for-the-badge)

## 🌐 Live Demo

**[Open the Quote Generator](https://quotegeneratorj.github.io)**

Try the same quote in [German](https://quotegeneratorj.github.io/?quote=1&lang=de), [Ukrainian](https://quotegeneratorj.github.io/?quote=1&lang=uk), or [English](https://quotegeneratorj.github.io/?quote=1&lang=en).

## ✨ Features

### Core Functionality

- **50 quotes in three languages.** Switch between German (`de`), Ukrainian (`uk`), and English (`en`). Quotes, categories, controls, dialogs, and status messages change together.
- **Random discovery without repeats.** The **New quote** button draws from entries you haven't seen in the current round. A progress counter shows how many you've discovered.
- **Resume where you left off.** The app remembers your current quote, round progress, language preference, and landscape in the same browser.

### User Experience

- **Favorites:** Save a quote in one language and revisit it in another. Open **Favorites** to select a saved entry.
- **Read aloud:** Listen to the quote and author in the selected language. Voice availability depends on your browser and installed voices.
- **Copy:** Copy the displayed translation with its author. If clipboard access is unavailable, a dialog lets you copy the text manually.
- **Share:** Send quote text to X/Twitter or WhatsApp. When the app is hosted online, Facebook and LinkedIn can share a link that opens the same quote in the same language.

### Visual and Responsive Design

- **Six photographic landscapes**, each paired with its own accent color and pale background.
- **Compact desktop reading view.** The photograph and quote sit side by side, with the available viewport height allocated to the reading area to avoid unnecessary page scrolling.
- **Stacked mobile layout.** On screens up to 840 pixels wide, the photograph moves above the quote. Content can scroll naturally on small screens or at high zoom.
- **Print styles** remove the photograph and interactive controls so the quote and author remain the focus.

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Show a new quote |
| `C` | Copy the current quote and author |
| `F` | Add or remove the current quote from favorites |
| `S` | Start or stop reading aloud |
| `Escape` | Stop reading aloud, or dismiss the active dialog |

The single-key shortcuts work when the page body has focus, no text is selected, and no dialog is open. Focused controls keep their standard keyboard behavior.

## 🚀 Installation

### Option 1: Use the Live Demo

Visit **[quotegeneratorj.github.io](https://quotegeneratorj.github.io)**. No account or installation is required.

### Option 2: Run Locally

```bash
git clone https://github.com/quotegeneratorj/quotegeneratorj.github.io.git
cd quotegeneratorj.github.io
```

Open `index.html` in a modern browser. No package installation or build step is needed.

To test through `localhost`, run the following from the repository directory if Python 3 is installed:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

### Option 3: Download the HTML

Download `index.html` and open it directly. Keep `favicon.ico` beside it if you want the browser tab icon. All quotes and translations are embedded in the HTML; only the landscape photographs require an internet connection.

## 📁 Project Structure

```text
quotegeneratorj.github.io/
├── index.html      # Application, styles, translations, and quote collection
├── favicon.ico     # Browser tab icon referenced by index.html
└── README.md       # Project documentation
```

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Semantic layout, native dialogs, language attributes, and accessible controls |
| CSS Grid and Flexbox | Viewport-aware desktop layout, stacked mobile view, and print styles |
| Vanilla JavaScript | Quote selection, localization, favorites, and sharing |
| Local Storage API | Browser-local preferences and reading progress |
| Web Speech API | Language-aware text-to-speech |
| Clipboard API | One-click copying with a manual fallback |
| Unsplash photographs | Landscape imagery with a color fallback if a photo cannot load |

The app uses system fonts and an inline SVG logo. It does not require Google Fonts, Font Awesome, a JavaScript framework, or a backend.

## 🎨 Available Landscapes

| Landscape | Accent | Background tint |
|-----------|--------|-----------------|
| Forest light | `#28543f` | `#e7eee2` |
| Mountain air | `#384f68` | `#e6ecf0` |
| Open water | `#245a68` | `#e1eeec` |
| Woodland path | `#435b32` | `#eaf0dc` |
| Alpine peaks | `#51486b` | `#ece8f1` |
| Desert sands | `#79472c` | `#f2e6d8` |

Changing the landscape keeps the current quote. Changing the language keeps both the quote and the landscape.

## 📂 Quote Categories

The collection has **24 categories**, displayed in the selected language:

Action · Beauty · Change · Courage · Dreams · Education · Friendship · Growth · Happiness · Heart · Hope · Journey · Kindness · Life · Love · Mindset · Motivation · Persistence · Purpose · Resilience · Self · Success · Truth · Wisdom

## 💾 Local Storage

| Key | Description |
|-----|-------------|
| `quotesFavorites` | Saved quotes, identified by their original English text and author so favorites work across languages |
| `quotesCurrentIndex` | Zero-based index of the current quote |
| `quotesUsedIndices` | Quote indices already discovered in the current round |
| `quoteTheme` | Selected landscape number, from `1` to `6` |
| `stillframeLanguage` | Selected interface language: `de`, `uk`, or `en` |

Data stays in the current browser and does not sync across devices. Clearing site data resets the collection and preferences. If storage is unavailable, the app still works for the current visit.

## 🤝 Contributing

1. Fork the repository.
2. Create a branch: `git checkout -b feature/your-change`.
3. Make your changes and test all three languages on desktop and mobile.
4. Commit and push your branch.
5. Open a pull request describing the change.

**Adding a quote?** Append it to the `quotes` array in `index.html` rather than inserting it between existing entries. Shared links and reading progress depend on the order. Include the author, category, and all three translations.

## 📋 Roadmap

- [x] German, Ukrainian, and English support
- [x] Browsable favorites and language-specific sharing links
- [ ] Expand the collection to 100+ quotes
- [ ] Search by quote text or author
- [ ] Filter by category
- [ ] Export a quote and landscape as an image
- [ ] Add offline photo caching and installable PWA support

## 📄 License

Application code: **MIT**. Landscape photographs are served by Unsplash and are subject to their respective image terms.

---

<p align="center">
  <a href="https://github.com/quotegeneratorj/quotegeneratorj.github.io">⭐ Star this repository</a>
</p>
