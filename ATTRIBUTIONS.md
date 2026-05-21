# References & Attributions

## Template

| Resource | Source | License |
|----------|--------|---------|
| Massively HTML5 UP Template | [https://html5up.net/massively](https://html5up.net/massively) | Creative Commons Attribution 3.0 (CC BY 3.0) |

The entire site structure (HTML skeleton, SCSS/CSS architecture, JavaScript logic for navigation, parallax scrolling, and responsive breakpoints) is based on the Massively template by **HTML5 UP** (@ajlkn).

---

## Fonts

| Resource | Source | Format |
|----------|--------|--------|
| Inter (body text) | [Google Fonts](https://fonts.google.com/specimen/Inter) | WOFF2 (via Google Fonts CDN), SIL Open Font License 1.1 |
| Montserrat (headings) | [Google Fonts](https://fonts.google.com/specimen/Montserrat) | WOFF2 (via Google Fonts CDN), SIL Open Font License 1.1 |
| Font Awesome 5 (icons) | [fontawesome.com](https://fontawesome.com) | Local copy (CSS + webfonts), Font Awesome Free License (SIL OFL 1.1 for fonts, MIT for CSS) |

The Google Fonts `@import` URL used:
```
https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,300;0,14..32,600;1,14..32,300&family=Montserrat:wght@700;900&display=swap
```

---

## JavaScript Libraries

| File | Source | Purpose |
|------|--------|---------|
| `assets/js/jquery.min.js` | [jQuery](https://jquery.com) (MIT License) | DOM manipulation, bundled with template |
| `assets/js/jquery.scrollex.min.js` | [Scrollex](https://github.com/ajlkn/jquery.scrollex) by @ajlkn | Parallax scroll effects |
| `assets/js/jquery.scrolly.min.js` | [Scrolly](https://github.com/ajlkn/jquery.scrolly) by @ajlkn | Smooth scrolling for `.scrolly` links |
| `assets/js/browser.min.js` | Part of Massively template by @ajlkn | Browser feature detection |
| `assets/js/breakpoints.min.js` | [Breakpoints](https://github.com/ajlkn/breakpoints) by @ajlkn | Responsive breakpoint management |
| `assets/js/util.js` | Part of Massively template by @ajlkn | Utility functions (CSS transitions, scrolling) |
| `assets/js/main.js` | Part of Massively template by @ajlkn, modified for this project | Main site logic (navigation, loading animation, fixed background `.bg` div) |
| Fancybox v6.1 | [Fancybox](https://fancyapps.com/fancybox/) via jsDelivr CDN | Image lightbox gallery |
| Isotope v3.0.6 | [Isotope](https://isotope.metafizzy.co) via jsDelivr CDN | Event category filtering |

The local scripts above are **original template code** by HTML5 UP / @ajlkn. The homepage also includes a short inline script that initialises Isotope filtering and Fancybox gallery behaviour.

---

## Images

| File | Source | Notes |
|------|--------|-------|
| `images/bg-main.jpg` | Provided by user | Site background image; locally compressed for web use |
| `images/event01.jpg` | Provided by user | Engineering Industry Networking Night; locally compressed for web use |
| `images/event02.jpg` | Provided by user | Graduate Pathways Panel; locally compressed for web use |
| `images/event03.jpg` | Provided by user | Beginner Project Workshop; locally compressed for web use |
| `images/event04.jpg` | Provided by user | Resume & LinkedIn Clinic; locally compressed for web use |
| `images/event05.jpg` | Provided by user | Meet & Connect Lunch; locally compressed for web use |
| `images/event06.jpg` | Provided by user | Innovation Challenge Day; locally compressed for web use |
| `images/about-us.jpg` | AI-generated image supplied by user | Generated with ChatGPT/OpenAI image tools, renamed and locally compressed for web use |
| `images/sponsor-01.jpg` | AI-generated image supplied by user | Sponsor logo artwork generated with ChatGPT/OpenAI image tools, renamed and locally compressed |
| `images/sponsor-02.jpg` | AI-generated image supplied by user | Sponsor logo artwork generated with ChatGPT/OpenAI image tools, renamed and locally compressed |
| `images/sponsor-03.jpg` | AI-generated image supplied by user | Sponsor logo artwork generated with ChatGPT/OpenAI image tools, renamed and locally compressed |
| `images/sponsor-04.jpg` | AI-generated image supplied by user | Sponsor logo artwork generated with ChatGPT/OpenAI image tools, renamed and locally compressed |

The original large PNG versions of the About image and sponsor logos were converted to JPEG and resized to reduce page weight. Event images were resized to 1200px wide where appropriate, and the background image was resized to 1599px by 900px.

---

## Written Content

| Content | Source |
|---------|--------|
| NEFS name & concept | Created for FIT1050 Assignment 3 (fictional student society) |
| Event names & descriptions | Created for the assignment |
| Committee member names | Created for the assignment (fictional) |
| Mission, history, "About" text | Created for the assignment |

All text content is original writing for this academic project. No external text sources were used.

---

## Embedded / Linked Resources Summary

| Type | External? | Details |
|------|-----------|---------|
| Google Fonts CSS | Yes | `fonts.googleapis.com` — loads Inter + Montserrat |
| Font Awesome | No | Local copy in `assets/css/fontawesome-all.min.css` + `assets/webfonts/` |
| Template JavaScript | No | Served locally from `assets/js/` |
| Fancybox and Isotope | Yes | Loaded from `cdn.jsdelivr.net` |
| All images | No | All served locally from `images/`; AI-generated/user-supplied assets are credited in the image table above |
| Social media links | Yes | Placeholder `#` links (Twitter, GitHub, YouTube) — not real accounts |
| Email link | Yes | `mailto:nefs@example.edu` — email protocol link |
