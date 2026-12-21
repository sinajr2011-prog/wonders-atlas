# Wonders of the World — Atlas

**A cinematic single-page atlas of 70 wonders in 51 countries, told in 560 photographs. And a small love letter to Changzhi.**

[![HTML](https://img.shields.io/badge/HTML-5-e34f26?logo=html5&logoColor=white)](#)
[![CSS](https://img.shields.io/badge/CSS-3-1572b6?logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)](#)
[![Single file](https://img.shields.io/badge/single--file-index.html-8b5cf6)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-22d3ee)](LICENSE)

70 Landmarks · 51 Countries · 560 Photos · 6 Continents

![Stars, glass and the Eiffel Tower — the dark, cinematic feel of the atlas](https://z-cdn.chatglm.cn/image-search-mcp/images-ppt/9ec826295d28.jpg)

> The world is one giant book — and every landmark is a spectacular page. Let's keep turning them, together.

## Features

- **Preloader** — a small spinning ring while the atlas wakes up, with a timed fallback so it never gets stuck.
- **Cursor glow** — a soft violet-cyan light that follows your pointer (desktop only, hidden on touch screens).
- **Particle starfield hero** — a live canvas of drifting, twinkling stars behind the title, plus floating light orbs.
- **Marquee** — every country name runs across the screen in a slow, seamless strip. Hover to pause it.
- **Featured picks** — three handpicked wonders with short blurbs, shown as large hero cards.
- **The full atlas** — a dense, responsive grid of all 70 landmarks, each card rotating through its own stack of photos.
- **Lightbox gallery** — click any card to open a full-screen viewer with:
  - Left and right arrow keys, on-screen buttons, and touch swipe to move between photos.
  - `ESC`, the close button, or a click on the backdrop to close.
  - A thumbnail strip that scrolls to and highlights the active photo.
  - A counter (`03 / 08`) and smooth preloading of the next and previous photos.
- **Scroll reveal** — sections and cards fade up as you scroll, with a small stagger for a wave effect.
- **Card tilt** — cards tilt in 3D under your pointer on desktop.
- **Responsive** — one fluid layout from a small phone to a wide monitor.
- **Reduced motion** — animations switch off for people who ask their system for less motion.
- **Zero dependencies, zero build step** — no framework, no bundler, no `npm install`. Just HTML, CSS and JavaScript.

## Run it

There is nothing to install. Open `index.html` in any modern browser.

The photographs load from their online sources, so you need an internet connection to see the images. Fonts come from Google Fonts.

## Structure

```
wonders-atlas/
├── index.html   # the whole site: markup, styles, data and logic in one file
├── README.md    # you are here
└── LICENSE      # MIT (code only)
```

Inside `index.html`:

| Part | What it holds |
| --- | --- |
| `<style>` | The full visual design: dark palette, glass cards, lightbox, motion. |
| `<body>` | Loader, nav, starfield hero, marquee, featured section, full gallery, interlude, footer, lightbox. |
| `LANDMARKS` | The data: 70 entries, each with a name, country, city, 8 photo URLs and an optional blurb. |
| `<script>` | Rendering, photo rotation, scroll reveal, lightbox controls, starfield and cursor glow. |

## Story

This page was built as a gift. The footer says it best:

> **For Changzhi**
> with love, from Sina

The idea was simple: collect the landmark of every country worth dreaming about, wrap them in a dark, starry, cinematic page, and give it to someone who loves to explore. It is meant to be opened slowly, scrolled through, and shared.

## Credits

- **Code and design** — Sina Jr ([@sinajr2011-prog](https://github.com/sinajr2011-prog)), released under the [MIT License](LICENSE).
- **Photographs** — all photos belong to their respective owners. They are shown here for personal, non-commercial use and are **not** covered by the MIT License. If you own a photo and want it removed, please open an issue.
- **Fonts** — Space Grotesk and Great Vibes, served by Google Fonts.

---

Made with care. 70 wonders, 51 countries, 560 photographs, one page.
