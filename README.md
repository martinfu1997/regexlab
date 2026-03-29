# RegexLab — Regex Tester & Visual Explainer

A beautiful, zero-dependency, single-file regex tester with real-time highlighting, plain-English explanations, and an interactive cheatsheet.

## Features

- **Real-time match highlighting** — see matches highlighted as you type, with up to 6 distinct colors for multiple matches
- **Preview mode** — toggle between editing and a rendered highlighted view of your test string
- **Flags selector** — toggle `g`, `i`, `m`, `s` flags individually
- **Match list** — every match shown with index position and capture group values
- **Plain-English explainer** — tokenizes your regex and describes each part in plain English (e.g. `\d+` → "Any digit" + "1 or more repetitions")
- **Cheatsheet sidebar** — clickable patterns for anchors, character classes, quantifiers, groups, and common presets (email, URL, IP, phone, date…)
- **Copy regex button** — copies `/pattern/flags` to clipboard
- **Dark / Light mode** — toggle in the header, dark by default
- **Responsive** — works on mobile and desktop

## Usage

No build step. No dependencies (only Google Fonts via CDN for typography).

```bash
open index.html
# or serve with any static server:
npx serve .
python3 -m http.server 8080
```

## Stack

- Vanilla HTML + CSS + JavaScript
- [Inter](https://fonts.google.com/specimen/Inter) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- No frameworks, no build tools, no npm

## Screenshot

Open `index.html` in your browser to see it live.

---

Made with care. Share it, star it, fork it.
