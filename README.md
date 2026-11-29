<div align="center">

  <img src="https://res.cloudinary.com/dbadhyp7x/image/upload/v1794904546/Gemini_Generated_Image_yzcvyxyzcvyxyzcv_cansmd.jpg" alt="Podcaster Logo" width="140" />
  <h1>Podcaster</h1>

  **A Neo-Brutalist static web platform for discovering and listening to podcasts.**

  Built purely with semantic HTML5 and modern CSS3, featuring bold borders, hard shadows, and a responsive multi-view layout.

  <p>
    <a href="https://github.com/deterry69/podcaster/blob/main/index.html" target="_blank">
      <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    </a>
    <a href="https://github.com/deterry69/podcaster/blob/main/css/styles.css" target="_blank">
      <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    </a>
    <a href="https://deterry69.github.io/podcaster/" target="_blank">
      <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages" />
    </a>
  </p>

</div>

---

## Contents

- [Briefing](#briefing)
- [The project](#the-project)
- [How to use it](#how-to-use-it)
- [Screenshots of the deployed site](#screenshots-of-the-deployed-site)
- [Mockups](#mockups)
- [Technologies and tools](#technologies-and-tools)
- [Methodology](#methodology)
- [Project structure](#project-structure)
- [How to run it](#how-to-run-it)
- [Tests](#tests)
- [Team](#team)

## Briefing

Design and build a static multi-page podcast web application using **exclusively HTML5 and CSS3** (no JavaScript or external CSS frameworks).

Main requirements of the brief:

- Build **three connected views**: a main catalog page, a podcast detail view, and an individual episode player view.
- Share a **single external stylesheet** across all pages to guarantee visual consistency.
- Display a catalog grid with cover art, title, author, category, and episode count, plus a static search bar UI.
- Include an episode listing table and a native HTML5 `<audio>` player with playback controls.
- Ensure a **responsive layout** adapted to desktop, tablet, and mobile viewports.

## The project

**Podcaster** reimagines a classic podcast directory with a **Neo-Brutalist** visual identity: thick `4px` solid black borders, hard offset drop shadows, high-contrast yellow and red accents, and a geometric stained-glass background pattern.

Because the project runs strictly on HTML and CSS without client-side scripting, the catalog showcases 12 popular Spanish-language podcasts while **Pokémon El Podcast** (hosted by Folagor, Sekiam & PokeÁlex) serves as the featured static example for the detail and episode playback views.

## How to use it

1. **Explore podcasts (`index.html`).** Browse the 12-podcast catalog grid, inspect categories and episode counts, or interact with the visual search bar and animated header loader. Click any podcast card to open its detail page.
2. **Podcast detail (`podcast.html`).** View the show's cover art, hosts, category, and description in the left sidebar alongside the episode counter and full episode table on the right. Click any episode title to open the player view, or use **Back** / the header logo to return home.
3. **Listen to an episode (`episode.html`).** Read the episode summary, view the 16:9 episode thumbnail, and use the native HTML5 audio bar to play, pause, scrub, or adjust the volume of the episode clip.

## Screenshots of the deployed site

<div align="center">
  <!-- Replace the src attributes below with your uploaded GitHub screenshot URLs -->
  <img width="260" alt="Home view - index.html" src="https://res.cloudinary.com/dbadhyp7x/image/upload/v1795959992/portada_cjgtyb.png" />
  <img width="260" alt="Podcast detail view - podcast.html" src="https://res.cloudinary.com/dbadhyp7x/image/upload/v1795959992/podcast_puyphn.png" />
  <img width="260" alt="Episode player view - episode.html" src="https://res.cloudinary.com/dbadhyp7x/image/upload/v1795959992/capitulo_fefjdf.png" />
</div>

---

## Mockups

The interface layout was structured using **Atomic Design** principles before writing the markup:

- **Atoms:** CSS custom properties (`:root`), `Montserrat` typography scale, color-coded category dots, and pill/square badges.
- **Molecules:** Search input wrapper, card footers, episode metadata tags, and the GitHub profile button.
- **Organisms:** Sticky navigation header, hero banner, 4-column podcast card grid, podcast metadata sidebar, episode table, native audio player box, and geometric footer banner.
- **Templates:** Single-column catalog layout (`index.html`) and asymmetric two-column sidebar + content layout (`podcast.html` and `episode.html`).

## Technologies and tools

**Technologies**

- **HTML5** (semantic structure: `<header>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<table>`, `<audio>`, `<footer>`)
- **CSS3** (Custom Properties, CSS Grid, Flexbox, transitions, `@keyframes` animations, and responsive `@media` queries at `1024px` and `768px`)

**Tools**

- Visual Studio Code (with Live Server)
- Git and GitHub (including GitHub Pages for static hosting)

**External resources**

- *Montserrat* typeface from Google Fonts
- UI icons from Font Awesome 6
- Cover artwork, custom Neo-Brutalist backgrounds, favicon, and MP3 audio clip hosted on Cloudinary

## Methodology

- **BEM (Block, Element, Modifier):** Used across all HTML classes and `css/styles.css` (e.g., `.podcast-card__image-wrapper`, `.header__nav-link--active`) to keep styles modular, readable, and free of specificity conflicts.
- **Shared Design System:** All layout spacing, borders, shadows, and brand colors are centralized in `:root` variables so all three views share a single stylesheet cleanly.
- **Git Workflow:** Incremental commits organized by view and component (`index.html`, `podcast.html`, `episode.html`, and responsive CSS adjustments).

## Project structure

```text
podcaster/
├── index.html          # Main catalog page with 12 podcasts and search UI
├── podcast.html        # Featured podcast detail view and episode table
├── episode.html        # Individual episode view with thumbnail and HTML5 audio player
├── css/
│   └── styles.css      # Shared Neo-Brutalist stylesheet and responsive breakpoints
└── README.md           # Project documentation
```

| View | File | Purpose |
|---|---|---|
| Home | `index.html` | Sticky header, hero banner, static filter input, and 12-card grid |
| Podcast | `podcast.html` | Two-column layout with show metadata sidebar and episodes table |
| Episode | `episode.html` | Episode synopsis, 16:9 thumbnail, and native MP3 `<audio>` player |

## How to run it

```bash
git clone [https://github.com/deterry69/podcaster.git](https://github.com/deterry69/podcaster.git)
cd podcaster
```

Open `index.html` directly in any web browser or launch it with the **Live Server** extension in Visual Studio Code. An internet connection is required to load Google Fonts, Font Awesome icons, and Cloudinary media assets.

## Tests

As a static HTML5/CSS3 application without JavaScript, verification was performed manually across key checkpoints:

- **Navigation & Links:** Verified all internal links (`index.html` ↔ `podcast.html` ↔ `episode.html`) and external GitHub links.
- **Responsive Breakpoints:** Tested layout adaptation in browser DevTools across desktop (`>1024px`), tablet (`1024px`), and mobile (`768px` and `375px`) viewports without horizontal overflow.
- **Media & Audio Playback:** Verified image aspect ratios (`object-fit: cover`) and native `<audio controls>` playback, scrubbing, and buffering from Cloudinary.

## Team

| Name | GitHub | Role |
|---|---|---|
| Alfonso | [deterry69](https://github.com/deterry69) | UI Design, HTML5 Markup & Neo-Brutalist CSS3 |

---