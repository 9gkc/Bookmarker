# Bookmarker — Local Bookmarks Manager

[![Live Demo](https://img.shields.io/badge/Live-Demo-0f766e?style=flat-square)](https://9gkc.github.io/Bookmarker/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> **Live demo:** [https://9gkc.github.io/Bookmarker/](https://9gkc.github.io/Bookmarker/)

## Overview

Bookmarker is a privacy-friendly bookmarks manager built with vanilla HTML, CSS, and JavaScript. Users can save, categorize, filter, export, and delete links directly in their browser without accounts, servers, or analytics.

## Features

- **Add bookmarks** — save a website name, URL, and category.
- **Category management** — create custom categories with suggestions from existing ones.
- **Filter by category** — switch between categories or show all bookmarks.
- **Delete bookmarks** — remove unwanted entries in one click.
- **JSON export** — export the saved bookmark list as a local backup file.
- **URL validation** — accepts valid HTTP and HTTPS URLs only.
- **Safe rendering** — bookmark values are rendered through DOM APIs, not HTML interpolation.
- **Local persistence** — all data stays in the browser's `localStorage`.
- **Responsive design** — usable across desktop and mobile screen sizes.

## Tech stack

- HTML5, CSS3, and JavaScript (ES6+)
- Browser `localStorage`
- GitHub Pages deployment via GitHub Actions

## Run locally

```bash
git clone https://github.com/9gkc/Bookmarker.git
cd Bookmarker
```

Open `index.html` in a modern browser. No server, build step, or dependency installation is required.

## Privacy

Bookmark titles, URLs, and categories are stored only in the current browser profile. The app does not transmit data to any server. Exported JSON files contain the same bookmark data, so store them responsibly.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before contributing, and follow [SECURITY.md](SECURITY.md) for private vulnerability reports.

## License

Licensed under the [MIT License](LICENSE).

## Contact

Ali Al-Karrar — [LinkedIn](https://linkedin.com/in/9gkc) · [Email](mailto:alkarara70cys@gmail.com)
