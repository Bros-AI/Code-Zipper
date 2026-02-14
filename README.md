<div align="center">

# {CodeZipper}

### Clean ZIP from any code folder — in seconds.

**Select a folder. Respect `.gitignore`. Download a clean ZIP.**
No upload. No server. 100% browser-side.

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-bros--ai.github.io-22d3ee?style=for-the-badge)](https://bros-ai.github.io/Code-Zipper/)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge)](LICENSE)
[![Made by Bros AI](https://img.shields.io/badge/Made_by-Bros_AI-a78bfa?style=for-the-badge)](https://bros.ai)

<br>

<a href="https://bros-ai.github.io/Code-Zipper/">
  <img src="assets/og-image.png" alt="Code Zipper Preview" width="680" />
</a>

<br><br>

[**Try it now →**](https://bros-ai.github.io/Code-Zipper/)

</div>

---

## 🤔 The Problem

You need to share your code — send it to a colleague, upload it to a platform, or archive a project. But your project folder is full of junk: `node_modules/`, `.git/`, `__pycache__/`, `dist/`, `.env` files, IDE configs…

Manually cleaning things up takes time. Forgetting one folder means a 500MB ZIP instead of 2MB.

## ✅ The Solution

**Code Zipper** reads your `.gitignore` automatically and strips everything you don't need. One click, one clean ZIP.

No install. No CLI. No signup. Just open the page and go.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🔒 | **100% Private** | Everything runs in your browser. Your files never leave your machine. Zero data sent to any server. |
| 🧹 | **Smart Filtering** | Automatically reads `.gitignore` (including nested ones) and skips `node_modules`, `.git`, `__pycache__`, IDE folders, and more. |
| ⚡ | **Instant Compression** | DEFLATE compression via JSZip. Handles thousands of files in seconds. |
| ⚙️ | **Custom Ignore Patterns** | Add extra patterns on top of `.gitignore` — skip `dist/`, `*.log`, `.env`, or anything else. |
| 📊 | **Real-time Log** | See exactly what's included and what's skipped as it happens. Full transparency. |
| 📱 | **Works Everywhere** | Responsive design. Works on desktop (Chrome, Edge) with the File System Access API. |
| 🔗 | **Share in One Click** | Built-in sharing to X/Twitter, LinkedIn, Reddit, Hacker News, and email. |
| 🌐 | **Open Source** | MIT licensed. Fork it, improve it, make it yours. |

---

## 🚀 Try It

### → [**bros-ai.github.io/Code-Zipper**](https://bros-ai.github.io/Code-Zipper/)

1. Click **"Select a folder"**
2. Pick your project directory
3. Watch it scan, filter, and compress
4. Download your clean `.zip`

That's it. No steps 5-10.

---

## 🎯 Perfect For

- **Sharing code** with teammates without sending 500MB of `node_modules`
- **Uploading projects** to platforms that accept ZIP files
- **Archiving repos** cleanly before switching machines
- **Submitting homework/assignments** without IDE clutter
- **Creating backups** of just the code that matters
- **Sending code to AI tools** (like Claude) without hitting file size limits

---

## 🛡️ Privacy First

Code Zipper is a **static HTML page**. There is no backend. No analytics. No tracking. No cookies.

Your files are read by your browser using the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API), compressed with [JSZip](https://stuk.github.io/jszip/), and the ZIP is generated entirely in memory.

**Nothing is ever uploaded. Nothing is ever stored.**

---

## 🧠 How It Works

```
Your Folder
├── .git/              ← skipped (always)
├── node_modules/      ← skipped (always)
├── .gitignore         ← read & parsed automatically
├── src/
│   ├── index.js       ✅ included
│   └── utils.js       ✅ included
├── dist/              ← skipped (in .gitignore)
├── .env               ← skipped (in .gitignore)
├── package.json       ✅ included
└── README.md          ✅ included

→ Clean ZIP: my-project.zip (only the good stuff)
```

**Default ignores** (always skipped, no config needed):
`.git`, `node_modules`, `.DS_Store`, `Thumbs.db`, `__pycache__`, `.idea`, `.vscode`, `*.pyc`, `.env.local`, `.next`, `.nuxt`, `.cache`, `.parcel-cache`, `.turbo`, `dist`, `build`

---

## 🖥️ Browser Support

Code Zipper uses the **File System Access API**, which is available in:

| Browser | Supported |
|---------|-----------|
| Chrome 86+ | ✅ |
| Edge 86+ | ✅ |
| Opera 72+ | ✅ |
| Firefox | ❌ (API not supported) |
| Safari | ❌ (API not supported) |

A warning is displayed automatically if your browser isn't supported.

---

## 🏗️ Self-Host / Contribute

Code Zipper is a **single HTML file** with zero dependencies (JSZip is loaded from CDN). To run it locally:

```bash
git clone https://github.com/Bros-AI/Code-Zipper.git
cd Code-Zipper
open index.html
```

No build step. No `npm install`. No config. Just open the file.

### Contributing

1. Fork this repo
2. Make your changes
3. Open a Pull Request

All contributions are welcome — bug fixes, features, design improvements, translations.

---

## 📣 Share Code Zipper

If you find it useful, spread the word:

[![Share on X](https://img.shields.io/badge/Share_on-X_%2F_Twitter-000000?style=flat-square&logo=x)](https://x.com/intent/tweet?text=Code%20Zipper%3A%20select%20a%20code%20folder%2C%20auto-respect%20.gitignore%2C%20get%20a%20clean%20ZIP.%20100%25%20browser-side%2C%20free%20%26%20open-source.&url=https%3A%2F%2Fbros-ai.github.io%2FCode-Zipper%2F)
[![Share on LinkedIn](https://img.shields.io/badge/Share_on-LinkedIn-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fbros-ai.github.io%2FCode-Zipper%2F)
[![Share on Reddit](https://img.shields.io/badge/Share_on-Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/submit?url=https%3A%2F%2Fbros-ai.github.io%2FCode-Zipper%2F&title=Code%20Zipper%20%E2%80%94%20Clean%20ZIP%20from%20any%20code%20folder)
[![Share on Hacker News](https://img.shields.io/badge/Share_on-Hacker_News-F0652F?style=flat-square&logo=ycombinator)](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fbros-ai.github.io%2FCode-Zipper%2F&t=Code%20Zipper%20%E2%80%94%20Clean%20ZIP%20from%20any%20code%20folder)

---

## 🔗 More from Bros AI

| Tool | Description | Link |
|------|-------------|------|
| **Image Resizer Pro** | Batch resize, compress & convert images | [Try it →](https://bros-ai.github.io/Image-Resizer-Pro/) |
| **Code Zipper** | Clean ZIP from any code folder | [Try it →](https://bros-ai.github.io/Code-Zipper/) |

Explore all our tools at **[bros.ai](https://bros.ai)**

---

## 📄 License

[MIT](LICENSE) — do whatever you want with it.

---

<div align="center">

Made with ❤️ by [**Bros AI**](https://bros.ai)

[GitHub](https://github.com/Bros-AI) · [X / Twitter](https://x.com/GauthierBros) · [LinkedIn](https://www.linkedin.com/in/gauthier-bros/)

</div>
