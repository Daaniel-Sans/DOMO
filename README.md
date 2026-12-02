# DOMO — Journal for Digital & Physical Life

This repository contains **DOMO**, a minimalist digital magazine exploring the boundaries between virtual and physical life. Originally developed as a Content Syndication Project for the Markup Languages course, the website focuses on indie video game culture and includes a functional RSS news feed.

The project has since been extended with **SOUNDTRACKS**, a new section dedicated to podcasts and audio culture, developed as part of the Web Interface Design (DIW) course.

## Project Datasheet

| Requirement | Details |
| :--- | :--- |
| **Original Topic** | Digital Magazine about Indie Video Games & Virtual Culture. |
| **Syndication Format** | RSS 2.0 (Validated). |
| **Hosting Platform** | GitHub Pages. |
| **Aggregator Used** | Feedly. |
| **Web URL** | [https://daaniel-sans.github.io/DOMO/](https://daaniel-sans.github.io/DOMO/) |
| **RSS Feed URL** | [https://daaniel-sans.github.io/DOMO/feed.xml](https://daaniel-sans.github.io/DOMO/feed.xml) |
| **SOUNDTRACKS URL** | [https://daaniel-sans.github.io/DOMO/podcasts/](https://daaniel-sans.github.io/DOMO/podcasts/) |

---

## Theme & Design Concepts

**DOMO** is a fictional publication exploring the boundaries between virtual and physical life. We moved away from the traditional neon "gamer" aesthetic, opting instead for a clean, brutalist, and editorial design.

- **Content:** We cover indie releases (*Stardew Valley*), alternative distribution platforms (*Itch.io*), and artistic analysis (*Blasphemous*).
- **Visual Style:** The site uses a monochromatic color palette (`#f8f7f2`) with classic typography (Georgia & Helvetica). Images are presented in black and white, revealing their original colors upon interaction (hover), simulating a print newspaper coming to digital life.

![DOMO original website](https://github.com/user-attachments/assets/5a97e73a-61f5-48c0-915f-ab3146583148)

## Development Updates

### December 2026 — SOUNDTRACKS Integration

DOMO has been extended with **SOUNDTRACKS**, a new section dedicated to podcasts and audio culture.

This update expands the magazine beyond its original focus on indie video games, introducing a new way to explore digital culture through audio content.

The new section includes:

- **Podcast Catalogue:** A catalogue featuring 12 podcast cards, arranged in a responsive grid.
- **Podcast Details:** Dedicated pages featuring podcast information, descriptions, and episode listings.
- **Episode Details:** Individual episode pages with descriptions and an integrated HTML5 audio player.

The implementation uses semantic HTML5 and CSS3, without JavaScript or external frameworks. The new pages reuse DOMO's original visual identity and navigation to maintain a consistent experience across the website.

SOUNDTRACKS is integrated into DOMO's main navigation and is located in the `podcasts/` directory.

## Project Structure

The repository is organized as follows:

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

### Main Project Files

- `index.html`: DOMO's main landing page, containing the magazine's structure, navigation, and article sections.
- `styles.css`: Main stylesheet for DOMO, including responsive layouts and interaction effects.
- `feed.xml`: XML file structured according to the RSS 2.0 standard.
- `podcasts/index.html`: SOUNDTRACKS podcast catalogue.
- `podcasts/podcast.html`: Individual podcast detail page, including its episode list.
- `podcasts/episode.html`: Individual episode detail page, including its description and audio player.
- `podcasts/css/styles.css`: Stylesheet for all SOUNDTRACKS pages.

## Technologies

- HTML5
- CSS3
- CSS Grid and Flexbox
- Responsive Web Design
- RSS 2.0
- HTML5 Audio

The SOUNDTRACKS section uses only HTML5 and CSS3, without JavaScript, CSS frameworks, or preprocessors.

## How to Run

The project is a static website and does not require a backend or build process.

### Option 1 — Open with a Browser

1. Clone or download this repository.
2. Open the project folder.
3. Navigate to the `podcasts/` directory.
4. Open `index.html` in Google Chrome to access the SOUNDTRACKS catalogue.

### Option 2 — Use Visual Studio Code

1. Open the repository folder in Visual Studio Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click `podcasts/index.html`.
4. Select **Open with Live Server**.

## Screenshots

### DOMO — SOUNDTRACKS Navigation

The SOUNDTRACKS section integrated into DOMO's main navigation.

![DOMO main page showing the SOUNDTRACKS navigation link](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224157/Captura_de_pantalla_20261202_160617_t90oby.png)

### Podcast Catalogue

The podcast catalogue displaying the available podcasts in a responsive card grid.

![SOUNDTRACKS podcast catalogue](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224153/Screenshot_2026-12-02_at_16-07-27_SOUNDTRACKS_DOMO_ijiwme.png)

### Podcast Details

A podcast detail page featuring its information and episode list.

![Beyond the Pixel podcast details](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224156/Screenshot_2026-12-02_at_16-07-54_Beyond_the_Pixel_SOUNDTRACKS_DOMO_shfkuh.png)

### Episode Details

An individual episode page featuring its description and HTML5 audio player.

![The Bransonverse episode details](https://res.cloudinary.com/da9tytxsu/image/upload/v1796224154/Screenshot_2026-12-02_at_16-08-13_The_Bransonverse_Faking_Claw_Machine_Physics_SOUNDTRACKS_DOMO_rz6dpl.png)

## Live Demo

The website is published using GitHub Pages.

- **DOMO:** [Visit the main website](https://daaniel-sans.github.io/DOMO/)
- **SOUNDTRACKS:** [Explore the podcast catalogue](https://daaniel-sans.github.io/DOMO/podcasts/)

## Validation

The RSS file structure has been validated using [XMLValidation.com](https://www.xmlvalidation.com/), ensuring that the `<channel>`, `<item>`, and `<guid>` elements comply with the RSS 2.0 standard.

The SOUNDTRACKS pages use semantic HTML5 elements and external CSS3 stylesheets.

## Workflow (Git & Branches)

To organize our collaboration, we set up a **Branching Strategy** to distribute the workload across different files. We worked with five branches:

1. **`main`**: The final production branch.
2. **`DEV`**: Intended as the integration branch.
3. **`HTML`**: Branch dedicated to structure and content.
4. **`CSS`**: Branch dedicated to design and styling.
5. **`RSS`**: Branch dedicated to the XML feed creation.

We aimed to merge our individual work into the `DEV` branch to consolidate changes before the final release. Finally, we performed a merge into `main` to prepare the files for deployment on GitHub Pages.

The SOUNDTRACKS extension was developed in a separate feature branch and subsequently integrated into `main`, where the updated website is published.

## Authors

Original DOMO project created by:

- **Daniel Pavón Téllez**
- **Isabel Ruiz Callejón**

SOUNDTRACKS extension developed by:

- **Daniel Pavón Téllez**
