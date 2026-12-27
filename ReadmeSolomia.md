# Solomiia: Virtual Girlfriend Chat

An interactive, single-page chat with Solomiia, an illustrated virtual character who replies in Ukrainian, English, and German. She remembers what you tell her, reacts with facial expressions, tells jokes and stories, and plays games. Everything runs in the browser using predefined texts and rules.

## Demo

💬 **Live demo:** [solomiajs.github.io](https://solomiajs.github.io)

## Features

### 👩 Visual Elements

- An inline SVG portrait with an embroidered blouse and flowers in her hair.
- Eight expressions: smiling, in love, shy, thoughtful, sad, angry, laughing, and surprised.
- She breathes, blinks, moves her lips as messages arrive, and follows the pointer with her eyes.
- The background changes with the time of day, and hearts float up at warm moments.

### 💬 Realistic Conversation

- **Natural pacing:** Typing pauses depend on message length, and longer replies arrive as several messages.
- **Chat details:** Timestamps, read marks, and emoji reactions.
- **Varied replies:** More than 40 conversation rules, with recently used replies avoided where alternatives exist.
- **Memory:** She remembers your name, hobby, favourite food, music, city, and more. Ask "What do you remember about me?" to see the list.
- **Follow-up questions:** She asks questions and responds to your answers.
- **Relationship level:** Kind messages, answers, and games raise it through four stages. Insults lower it.
- **Initiative:** She can write first after a quiet spell, and she greets you when you return after three hours or more.
- **Quick replies:** Suggested buttons change with the conversation.

### 🎮 Games

| Game | How it works |
|------|--------------|
| **Guess the number** | Find a number from 1 to 10 using "higher" and "lower" hints. |
| **Rock, paper, scissors** | First to three wins. Play with words, buttons, or ✊ ✌️ ✋. |
| **Riddles** | Eight riddles per language. Ask for a hint or give up at any time. |

### 🌐 Languages

Switch between **Ukrainian (UK, default)**, **English (EN)**, and **German (DE)**. The interface updates immediately, while earlier messages stay in their original language. She also recognizes many messages written in a language other than the selected one, and uses the vocative case for Ukrainian names.

### 💾 State Persistence

When local storage is available, the browser remembers the last 300 messages, saved facts, relationship level, current game, language, theme, and other settings. If the page closes before she answers, she replies the next time it opens.

### 🎨 Themes & Settings

- Toggle between light and dark themes. The first visit follows the device preference.
- Turn the message sound on or off. It is generated with the Web Audio API.
- Choose whether she can write first.
- **Start over** clears the chat, memory, and relationship level after confirmation in a custom popup. Language, theme, sound, and initiative settings are preserved.
- With the device's **reduced-motion** preference enabled, CSS animations are effectively disabled. Blinking and lip movement remain.

### 📱 Responsive Design

In portrait orientation, Solomiia appears above the chat. In landscape orientation, she appears beside it, with tighter spacing on short screens. The layout also accounts for display notches and other safe areas.

### ⌨️ Keyboard Controls

| Key | Action |
|-----|--------|
| `Enter` | Send the message |
| `Tab` / `Shift+Tab` | Move between controls |
| `Esc` | Close settings or cancel the popup |

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/solomiajs/solomiajs.github.io.git
   ```
2. Open `index.html` in a modern browser.

No build step, package installation, or server is required. To publish the app, host the file on any static website, such as GitHub Pages.

## Usage

1. Open the app and choose **UK**, **EN**, or **DE**.
2. Tell Solomiia your name.
3. Type a message or select a quick reply.
4. Say "Let's play a game" to choose a game, or "Stop" to end one.
5. Select **⚙** to change settings or start over.

## Customization

All dialog content is in `index.html`:

| Constant | Contents |
|----------|----------|
| `UI` | Interface text and general quick replies |
| `CHIPS`, `CHIPS_DE` | Quick replies for questions and games |
| `RULES`, `RULES_DE` | Conversation topics, trigger phrases, and replies |
| `ANSWERS`, `ANSWERS_DE` | Reactions to answers |
| `STARTERS`, `STARTERS_DE` | Questions she asks |
| `FALLBACK`, `FALLBACK_DE` | Replies to unrecognized messages |
| `RIDDLES` | Riddles, accepted answers, and hints |

### Add a Topic

Add the Ukrainian and English versions to `RULES`:

```js
{id:'garden', mood:'smile', aff:1,
 uk:'сад|квіт*', en:'garden*|flower*',
 r:{
   uk:['Обожнюю квіти 🌷|А які подобаються тобі?#open'],
   en:['I love flowers 🌷|Which ones do you like?#open']
 }},
```

Then add the German version to `RULES_DE` under the same `id`:

```js
garden:['garten|blume*', ['Ich liebe Blumen 🌷|Welche magst du?#open']],
```

Every rule needs an entry in both places, otherwise the app will not start.

| Syntax | Meaning |
|--------|---------|
| `\|` in a trigger | Separates alternative phrases |
| `*` in a trigger | Matches any word ending |
| `\|` in a reply | Starts a new message |
| `{n}` | Inserts a comma and the user's name, if known |
| `#open` | Marks a question she expects an answer to |
| `aff` | Changes the relationship level |

Rules higher in the list take priority.

## Privacy & Limitations

- The app makes no network requests. Messages stay in the browser's local storage, unencrypted, so anyone using the same browser profile can read them.
- Solomiia is a fictional character, not a real person or an AI language model. She recognizes phrases, so she may misunderstand unusual messages.
- If a message suggests a crisis, she responds with helpline information. This relies on simple phrase matching and is not a substitute for professional help.

## Technologies

- **HTML5 and inline SVG** for the page and character illustration
- **CSS Grid, Flexbox, custom properties, and keyframe animations** for layout, themes, and movement
- **Vanilla JavaScript** for the dialog engine, games, and interaction
- **Web Audio API** for the message sound
- **Local Storage API** for saved conversations and preferences

## License

MIT
