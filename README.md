# 📦 JavaScript Playground ⚡ Online JS Compiler

**Write and run JavaScript code instantly — right from your Firefox toolbar.**  
A sleek, dark‑themed JavaScript playground with live evaluation, persistent storage, and full console capture. Click the icon, write code, and see results in real time.

[![Firefox Add‑on](https://img.shields.io/badge/Firefox-Add--on-FF7139?logo=firefoxbrowser)](https://addons.mozilla.org/en-GB/firefox/addon/javascript-compiler/)  [![Version](https://img.shields.io/badge/version-1.0-blue)](https://github.com/onyxwizard/live-js-evaluator)  [![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

### Sample Output:
<img width="1600" height="853" alt="0" src="https://github.com/user-attachments/assets/831a9391-2778-4b76-9fc0-0b7476a5c060" />

## ✨ Features

- **One‑click access** – Click the toolbar icon to open the playground in a new tab.
- **Live evaluation** – Code runs automatically as you type (toggle with “AUTO”).
- **Full console capture** – All `console.log` output is shown, along with the function’s return value.
- **Error handling** – Syntax and runtime errors are clearly displayed with neon‑red highlighting.
- **Persistent code** – Your code is saved automatically; it’s still there when you come back.
- **Neon cyber theme** – Glowing cyan, pink, and green accents on a deep black background.
- **CodeMirror editor** – Syntax highlighting, line numbers, and a beautiful `darcula` theme.
- **Keyboard shortcut** – `Ctrl+Enter` to force a run at any time.
- **Self‑contained** – All libraries (CodeMirror) are bundled locally – no external CDN dependencies.


## 🚀 Installation

### ✅ From Firefox Add‑ons (Recommended)
Once published, install directly from [addons.mozilla.org](https://addons.mozilla.org/en-GB/firefox/addon/javascript-compiler/) with one click.

### 🛠️ From Source (Temporary Add‑on)
1. Download or clone this repository:
   ```bash
   git clone https://github.com/onyxwizard/live-js-evaluator.git
   ```
2. Open Firefox and go to `about:debugging`.
3. Click **This Firefox** → **Load Temporary Add‑on**.
4. Navigate to the extension folder and select any file (e.g. `manifest.json`).

The extension will be loaded until you restart Firefox. To keep it permanently, package it as a `.xpi` and sign it via AMO.

## 📖 Usage

1. **Click the extension icon** in the toolbar – a new tab opens with the playground.
2. **Write JavaScript** in the left editor. The right panel shows the output.
3. **AUTO** is enabled by default – code runs 0.5 s after you stop typing.
4. **Click RUN** to evaluate immediately, or press `Ctrl+Enter`.
5. **CLEAR** wipes the editor and output.
6. Your code is **automatically saved** – close the tab and reopen it; everything is still there.

**What is shown in the output?**
- All `console.log()` calls (formatted nicely).
- The return value of the evaluated script (if any).
- Clear error messages with stack traces (simplified).

## 🧪 Example

```javascript
// Welcome to the JS Playground 🧬
// Auto‑run is ON

const wizard = {
  name: 'onyx',
  tool: 'Live JS Evaluator'
};

console.log(wizard.name);   // appears in the console log
wizard.tool.toUpperCase();  // return value: "LIVE JS EVALUATOR"
```


## 🗂️ Project Structure

```
live-js-evaluator/
├── assets/
│   └── icons/
│       └── icon_js_32.png      # Toolbar icon
├── lib/
│   └── codemirror/            # Bundled CodeMirror (no CDN)
│       ├── codemirror.min.css
│       ├── codemirror.min.js
│       ├── mode/
│       │   └── javascript/
│       │       └── javascript.min.js
│       └── theme/
│           └── darcula.min.css
├── background.js              # Opens playground on icon click
├── manifest.json              # Firefox extension manifest (v2)
├── playground.html            # Main UI
├── playground.js              # Editor logic, evaluation, storage
├── style.css                  # Neon cyber theme
└── README.md                  # You are here
```

## 🔧 Development

### 🔨 No build step – just edit and reload
1. Make changes to the source files.
2. Go to `about:debugging` → **This Firefox** → **Reload** next to the temporary extension.

### 📦 Packaging for AMO
1. Zip the entire folder:
   ```bash
   zip -r live-js-evaluator.zip * -x "*.git*" "*.DS_Store"
   ```
2. Upload the `.zip` to [addons.mozilla.org](https://addons.mozilla.org/developers/) and follow the signing process.

> **Note:** Firefox requires all extensions to be signed. Temporary loading is fine for development.

## 🔐 Permissions

| Permission | Reason |
|------------|--------|
| `storage`  | Saves your code locally so it persists between sessions. |
| `tabs`     | Opens the playground in a new tab when you click the toolbar icon. |

No data is ever sent to any server – everything stays on your machine.

## 🤝 Contributing

Issues, ideas, and pull requests are welcome!  
Please open an issue first to discuss significant changes.


## 📄 License

[MIT](LICENSE) © 2026 [onyxwizard](https://github.com/onyxwizard)

## 💬 Author

Created with ⚡ by **onyxwizard**.  
Feel free to reach out via GitHub.

> *“Code is poetry, and it should look good while it runs.”*
