# DOMO — Journal for Digital & Physical Life

DOMO is a digital magazine exploring the boundaries between virtual and physical life. Originally developed as a Content Syndication Project for the Markup Languages course, it focuses on indie video games and digital culture.

In December 2026, the project was expanded with **SOUNDTRACKS**, a new section dedicated to podcasts, developed as part of the Web Interface Design (DIW) course.

## About DOMO

DOMO explores digital culture through an editorial and minimalist visual identity. Its content covers indie video games, alternative distribution platforms and the relationship between digital and physical experiences.

The design combines a neutral colour palette (`#f8f7f2`), classic typography and black-and-white imagery that reveals its original colours on hover.

![DOMO original website](https://github.com/user-attachments/assets/5a97e73a-61f5-48c0-915f-ab3146583148)

### Original Project Information

- **Topic:** Indie video games and digital culture.
- **Syndication:** RSS 2.0.
- **RSS Feed:** [`feed.xml`](https://daaniel-sans.github.io/DOMO/feed.xml)
- **Hosting:** GitHub Pages.
- **Aggregator:** Feedly.

## SOUNDTRACKS — Podcast Section

SOUNDTRACKS extends DOMO's editorial concept into the world of podcasts and audio culture. It reuses the magazine's visual identity and navigation to maintain a consistent experience across the website.

The section consists of three interconnected views:

1. **Podcast Catalogue:** A responsive grid displaying 12 podcasts.
2. **Podcast Details:** Podcast information and a list of episodes.
3. **Episode Details:** Individual episode information, description and an HTML5 audio player.

The interface was built using semantic HTML5 and CSS3, without JavaScript or external frameworks, following the requirements of the DIW assignment.

### Screenshots

**DOMO navigation**

![DOMO navigation with SOUNDTRACKS](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224157/Captura_de_pantalla_20261202_160617_t90oby.png)

**Podcast catalogue**

![SOUNDTRACKS podcast catalogue](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224153/Screenshot_2026-12-02_at_16-07-27_SOUNDTRACKS_DOMO_ijiwme.png)

**Podcast details**

![Beyond the Pixel podcast details](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224156/Screenshot_2026-12-02_at_16-07-54_Beyond_the_Pixel_SOUNDTRACKS_DOMO_shfkuh.png)

**Episode details**

![The Bransonverse episode details](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224154/Screenshot_2026-12-02_at_16-08-13_The_Bransonverse_Faking_Claw_Machine_Physics_SOUNDTRACKS_DOMO_rz6dpl.png)

## Project Structure

```text
DOMO/
├── index.html
├── styles.css
├── feed.xml
├── README.md
├── stardew.jpg
└── podcasts/
    ├── index.html
    ├── podcast.html
    ├── episode.html
    └── css/
        └── styles.css
```

The original DOMO website is located in the root directory. SOUNDTRACKS is contained in `podcasts/`, with its own HTML pages and stylesheet.

## Technologies

- HTML5
- CSS3
- CSS Grid and Flexbox
- Responsive Web Design
- RSS 2.0
- HTML5 Audio

## How to Run

This is a static website. No backend or build process is required.

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Open `podcasts/index.html` directly in your browser, or use the Live Server extension.

## Live Website

- **DOMO:** [Visit the main website](https://daaniel-sans.github.io/DOMO/)
- **SOUNDTRACKS:** [Explore the podcast catalogue](https://daaniel-sans.github.io/DOMO/podcasts/)

## Validation

The original RSS feed was validated using [XMLValidation.com](https://www.xmlvalidation.com/), checking its RSS 2.0 structure and elements.

The SOUNDTRACKS section uses semantic HTML5 and external CSS3 stylesheets.

## Development & Credits

The original DOMO project was developed collaboratively using Git branches for HTML, CSS, RSS and integration work.

The SOUNDTRACKS extension was developed in a separate feature branch and later merged into `main` for publication.

**Original DOMO project**
- Daniel Pavón Téllez
- Isabel Ruiz Callejón

**SOUNDTRACKS extension**
- Daniel Pavón Téllez

---

*DOMO MAGAZINE © 2026 — TOKYO / SEVILLE*
