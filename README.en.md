# File name standardizer

[Português](README.md) · **English**

A web tool that turns messy titles into clean file names: just paste, choose the format and copy.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Demo:** https://maria-brito15.github.io/file-name-standardizer/index.en.html

![Application interface](interface.png)

## Features

- Four output formats, shown side by side
- One-click copy
- History of the last 30 conversions
- Light and dark theme
- Interface in Portuguese and English

## Tech stack

| Layer | Choice |
|---|---|
| Interface | HTML and CSS |
| Logic | JavaScript, no dependencies |
| Storage | `localStorage` |
| Hosting | GitHub Pages |

## Why it exists

Removing accents, replacing spaces with underscores and lowercasing everything is tedious by hand, and asking an AI every time gets tiring too. It should be just one button. The inspiration was [Convert Case](https://convertcase.net/), but focused on file names.

## Formats

| Format | What it does | Example |
|---|---|---|
| Full | Keeps every word | `aplicacao_de_integrais_e_transformada_de_fourier` |
| Summarized | Removes articles and prepositions | `aplicacao_integrais_transformada_fourier` |
| Compact | Keeps the first 5 keywords | `aplicacao_integrais_transformada_fourier_transcricao` |
| Abbreviated | Uses the first 4 letters of each word | `apli_inte_tran_four_tran` |

All of them support a date prefix (`YYYYMMDD`), uppercase letters and hyphens instead of underscores.

## Getting started

Use the [online version](https://maria-brito15.github.io/file-name-standardizer/index.en.html), or download the project and open `index.en.html` in your browser:

```bash
git clone https://github.com/maria-brito15/file-name-standardizer.git
cd file-name-standardizer
```

## Project structure

```
index.html      # Portuguese version
index.en.html   # English version
script.js       # normalization, formats and history
style.css       # theme and layout
```

## How it works

The text goes through independent steps in `script.js`:

1. `TextNormalizer` removes accents and special characters.
2. `StopWords` filters out articles and prepositions.
3. `ConversionStrategies` applies the chosen format.
4. `OutputFormatter` handles the separator, uppercase and date.

To create a format, just add a key to `ConversionStrategies`.

---

Developed by [Duda P. Brito](https://dudabrito.netlify.app/)

If this tool helped you, [buy me a coffee on Ko-fi](https://ko-fi.com/dudapbrt) ☕
