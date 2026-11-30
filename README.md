# ✦ BhashaSathi: Your Everyday Civic Assistant

BhashaSathi is a voice-first, multilingual web prototype that helps citizens understand government services in plain language. Speak (or tap) to get simple guidance on certificates, required documents and government schemes in **English, Hindi and Bengali**.

> ⚠️ **This is a demonstration prototype.** It does not connect to any government system, does not submit applications, and provides only general guidance. Always verify requirements on the official government portal or with the issuing authority.

---

## ✨ Features

- 🎙 **Voice input**: speak naturally using the browser's built-in speech recognition
- 🔊 **Voice output**: answers are read aloud, with a "Listen again" button
- 🌐 **Multilingual**: English (`en-IN`), Hindi (`hi-IN`) and Bengali (`bn-IN`)
- 📄 **Service shortcuts**: quick cards for Certificates, Government Schemes, Documents and Everyday Help
- 📌 **Saved progress (demo)**: remembers that you opened income certificate guidance, stored locally on your device
- 💡 **Daily tip** and a clear privacy / safety notice
- 📱 **Responsive design**: desktop layout plus a mobile bottom navigation bar
- 🪶 **Zero dependencies**: a single HTML file, no build step, no backend

---

## 🚀 Getting Started

### Run locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/bhashasathi.git
   cd bhashasathi
   ```
2. Open `index.html` in your browser.

That's it. No installation or build step is needed.

> 💡 For the most reliable microphone behaviour, serve the file over `localhost` or HTTPS rather than opening it with `file://`:
> ```bash
> python3 -m http.server 8000
> # then visit http://localhost:8000
> ```

### Browser support

| Feature | Recommended browser |
|---|---|
| Speech recognition (voice input) | Google Chrome / Chromium-based browsers |
| Speech synthesis (voice output) | Most modern browsers |

Voice input relies on the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`), which is not available in all browsers. If it is unsupported, the app shows a message and the service cards can still be used by tapping.

Hindi and Bengali voice output depends on the voices installed on your device or OS. If a voice is missing, the text answer is still displayed.

---

## 🧭 How It Works

1. **Choose a language** from the dropdown in the top bar.
2. **Tap the microphone** and speak, for example *"income certificate"*, *"what documents do I need?"* or *"government schemes"*.
3. The transcript is matched against simple **keyword patterns** (in all three languages) to pick a topic.
4. The matching answer is shown in the chat box and **spoken aloud**.
5. Alternatively, tap one of the **service cards** to get an answer directly.

If nothing matches, BhashaSathi falls back to a general help message.

### Supported topics

| Topic | Example keywords |
|---|---|
| Income certificate | `income`, `certificate`, `आय`, `ইনকাম`, `সার্টিফিকেট` |
| Documents checklist | `document`, `checklist`, `दस्तावेज`, `নথি` |
| Government schemes | `scheme`, `योजना`, `প্রকল্প` |
| General help | anything else |

---

## 🗂 Project Structure

```
bhashasathi/
├── index.html    # Complete app: HTML, CSS and JavaScript
└── README.md
```

Inside `index.html`:

- **CSS**: design tokens in `:root`, responsive breakpoints at `800px` and `550px`
- **`answers` object**: all response text, keyed by topic and language
- **`process(text)`**: keyword matching on the voice transcript
- **`ask(type)`**: shows an answer and saves demo progress
- **`speak(message)`**: text-to-speech via `speechSynthesis`
- **`listen()`**: starts and stops speech recognition

---

## ➕ Customising

### Add a new topic

1. Add an entry to the `answers` object with all three languages:
   ```js
   "pension": {
     "en-IN": "...",
     "hi-IN": "...",
     "bn-IN": "..."
   }
   ```
2. Add a keyword rule in `process()`:
   ```js
   else if (/pension|पेंशन|পেনশন/.test(text)) {
     ask("pension");
   }
   ```
3. (Optional) Add a service card that calls `ask('pension')`.

### Add a new language

1. Add an `<option>` to the `#language` select using a BCP 47 code (for example `ta-IN`).
2. Add a greeting in `setLanguage()`.
3. Add a translation for each topic in `answers`, and extend the keyword patterns in `process()`.

---

## 🔒 Privacy & Safety

- No data is sent to any server by this app's code. The only thing stored is a short progress message in your browser's `localStorage` (key: `bhasasathiProgress`).
- Speech recognition in Chrome is performed by the browser vendor's speech service, so audio may be processed outside your device. Check your browser's privacy policy.
- Never share passwords, OTPs or banking details with any assistant, including this one.
- Answers are general and may be out of date or differ by state and authority. Verify on official government websites.

---

## ⚠️ Known Limitations

- Keyword matching is simple. It does not understand full sentences or context.
- Answers are static, pre-written text. Only the income certificate, documents, schemes and help topics exist.
- The "Your activity" panel is a demo and tracks only the income certificate guidance.
- Google Fonts are loaded from the web, so the layout falls back to system fonts when offline.
- The user avatar is a static placeholder; there is no login or account system.

---

## 🛣 Roadmap Ideas

- [ ] Connect to an LLM or NLU service for natural-language understanding
- [ ] Link to official state portals (for example e-District services)
- [ ] Add more languages (Tamil, Telugu, Marathi, Gujarati and others)
- [ ] State-wise document checklists
- [ ] Step-by-step application walkthroughs
- [ ] Offline support as a Progressive Web App (PWA)
- [ ] Accessibility improvements (ARIA labels, keyboard navigation, larger text mode)

---

## 🤝 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE). Replace this section if you choose a different license.

---

<p align="center">Built with care for every citizen. 🇮🇳</p>
