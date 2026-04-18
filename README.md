# 🔬 diffscope — forensic diff tool

> *Paste two versions. Get instant forensic insight.*

A beautiful, zero-dependency HTML diff tool that goes beyond red/green lines. Drop one file in your browser — no install, no server, no backend.

## ✨ Features

| Feature | Description |
|---|---|
| **Side-by-side diff** | Line-by-line comparison with character-level highlighting on modified lines |
| **Unified diff** | Traditional single-column diff view |
| **Token diff** | Word-by-word comparison across both versions |
| **Character heatmap** | Visual intensity map showing *where* changes cluster |
| **Similarity score** | 0–100% match score with animated progress bar |
| **Smart summary** | One-line plain-English description of what changed |
| **Stats bar** | Added / deleted / modified / unchanged / net lines at a glance |

## 🚀 Usage

Just open `index.html` in your browser. That's it.

```bash
git clone https://github.com/OrbitScript/diffscope
open diffscope/index.html   # macOS
# or double-click index.html on Windows/Linux
```

Or use it directly via GitHub Pages — no install ever needed.

## 💬 Works for anything

- Python, JavaScript, TypeScript, Go, Rust… any code
- JSON / YAML / TOML configs
- SQL queries
- API responses
- Markdown / documentation
- Any plain text

## 🎨 Design

Dark terminal aesthetic. IBM Plex Mono. Scanline overlay. Everything intentional.

- `--` deleted lines in red
- `++` added lines in green
- `~~` modified lines in amber with character-level diffing
- Heatmap shows change density across the entire file

## 📄 License

MIT — one file, open forever.
