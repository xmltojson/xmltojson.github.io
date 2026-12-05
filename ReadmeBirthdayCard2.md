# Birthday Card

An interactive, single-page birthday card with a cherry-topped chocolate cake, flickering candles, and fireworks. Personalize it with a name and age, then share a link that opens the card for the recipient.

## Demo

🎂 **Live demo:** [birthdaycardj.github.io](https://birthdaycardj.github.io)  
🎁 **Personalized example:** [Open Anna’s 30th birthday card](https://birthdaycardj.github.io/?name=Anna&age=30)

## Features

### 🎂 Visual Elements

- An SVG chocolate cake with cream and cherry filling, glossy ganache, and cherries on top.
- One to five flickering candles based on age. Blowing them out dims their glow and sends a wisp of smoke up from each wick.
- A golden star rises from a candle, followed by fireworks, colored spark trails, and falling confetti.

### 🎮 Interactive Features

- **Blow out candles:** Click the button or swipe up on the cake. The card counts one wish and starts the celebration automatically.
- **Celebrate:** Replay the fireworks without changing the wish count.
- **Personalize:** Enter a name of up to 20 characters and choose an age from 1 to 150. Changing the age relights the candles.
- **Copy link:** Share the current name and age. If clipboard access is unavailable, the card displays a selectable link instead.
- **Reset:** Clear the name and wishes, return the age to 1, and relight the candle. Language, theme, and sound preferences are preserved.

### 🌐 Languages

Switch between **German (DE, default)**, **Ukrainian (UK)**, and **English (EN)**. The greeting, controls, status messages, and accessibility labels update together without clearing the card.

### 💾 State Persistence

When local storage is available, the browser remembers the recipient’s name, age, candle status, wish count, language, theme, and sound settings. A shared link carries the **name and age**, not the sender’s wish count or preferences.

### 🎨 Themes & Settings

- Toggle between light and dark themes.
- Enable optional chimes and a celebration melody, generated with the Web Audio API.
- The card respects the device’s **reduced-motion** preference: animated effects are disabled, while greetings, controls, and wishes still work.

### 📱 Responsive Design

The cake and controls sit side by side on desktop, with tighter spacing in short windows to reduce scrolling. On narrow screens, the cake appears above the controls. The swipe gesture is limited to the illustration so the form remains easy to use.

### ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` or `B` | Blow out the candles |
| `C` | Celebrate |
| `R` | Reset the card |
| `↑` | Increase age |
| `↓` | Decrease age |

Shortcuts are inactive while a text field or button has focus, so typing and standard keyboard controls work normally.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/birthdaycardj/birthdaycardj.github.io.git
   ```
2. Open `index.html` in your browser.

No build step, package installation, or server is required to run the card locally. To send a link others can open, use the live demo or host the files on a static website.

## Usage

1. Open the card and choose **DE**, **UK**, or **EN**.
2. Enter the recipient’s name and set their age with **−** and **+**.
3. Select **Copy link** to share the personalized card.
4. Make a wish and blow out the candles. Select **Celebrate** anytime to replay the fireworks.

### Personalize a Card by URL

Add `name`, `age`, or both to the card’s URL:

| Parameter | Accepted value | Example |
|-----------|----------------|---------|
| `name` | Unicode text, limited to 20 characters | `name=Олена` |
| `age` | A whole number from 1 to 150 | `age=25` |

```text
https://birthdaycardj.github.io/?name=Олена&age=25
```

Each valid parameter overrides only its corresponding saved value. For example, `?age=40` changes the age but keeps the saved name. An invalid age is ignored. If a link changes the recipient or age, the card opens with lit candles and a fresh wish count.

For names containing spaces or symbols such as `&`, use **Copy link** to handle URL encoding automatically.

## Technologies

- **HTML5 and inline SVG** for the card and cake illustration
- **CSS Grid, Flexbox, gradients, and keyframe animations** for layout, lighting, flames, and smoke
- **Vanilla JavaScript and the Canvas API** for interaction, fireworks, and confetti
- **Web Audio API** for synthesized sound effects
- **Local Storage, URL, and Clipboard APIs** for saved preferences and personalized links

## License

MIT
