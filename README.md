<p align="center">
  <img src="docs/banner.svg" alt="Lumina Homes — homes with colour, light, and a Sunday worth staying for. By Paul Osamo." width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Lumina%20Living-Kenyan%20homes%20desk-6d28d9?style=for-the-badge" alt="Lumina Living">
  <img src="https://img.shields.io/badge/Stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JavaScript-ff2d95?style=for-the-badge" alt="HTML, CSS, and JavaScript">
  <img src="https://img.shields.io/badge/Hosted%20on-Vercel-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Hosted on Vercel">
  <img src="https://img.shields.io/badge/By-Paul%20Osamo-7c5cff?style=for-the-badge" alt="By Paul Osamo">
</p>

<p align="center">
  <a href="https://lumina-homes-beta.vercel.app">
    <img src="docs/live-demo.svg" alt="Live demo" width="280" height="56">
  </a>
</p>

<p align="center">
  <a href="https://lumina-homes-beta.vercel.app"><strong>lumina-homes-beta.vercel.app</strong></a>
  ·
  <a href="https://paulosamo.vercel.app">Portfolio</a>
  ·
  <a href="https://github.com/paulosamo">GitHub</a>
</p>

<p align="center">
  Lumina Living is a static real estate showcase for a small Kenyan desk.<br>
  Search sample homes to buy or rent in Nairobi, on the coast, and in Nanyuki,<br>
  then save, compare, and send a viewing request that stays in the browser.
</p>

<p align="center">
  <em>The listings, prices, and people on the site are demonstration content. Forms do not email a real office.</em>
</p>

<p align="center">
  <img src="docs/screenshots/hero-devices.jpg" alt="Lumina Living homepage on desktop in a browser frame, beside the same page on mobile" width="100%">
</p>

<p align="center">
  <img src="docs/screenshots/home-scroll.gif" alt="Scrolling the Lumina Living homepage, from the hero search through moods, featured homes, and the three-step guide" width="860">
</p>

## Features

<table>
  <tr>
    <td align="center" width="33%">
      <strong>🔎 Search by place</strong><br>
      Place, offer, type, and town, with shortcuts for Karen, rentals, the coast, and homes under KES 20M.
    </td>
    <td align="center" width="33%">
      <strong>🎨 Five moods</strong><br>
      Garden, city, ocean, highland, and family — start with the light you want, then the street.
    </td>
    <td align="center" width="33%">
      <strong>🗺️ Neighbourhoods</strong><br>
      Cards for streets such as Karen, Westlands, Kilimani, Nyali, Diani Beach, and Nanyuki.
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>🏡 Filterable listings</strong><br>
      Sort, budget slider, active-filter chips, and shareable query strings.
    </td>
    <td align="center">
      <strong>🖼️ Property pages</strong><br>
      Photo gallery, lightbox, amenities, OpenStreetMap pin, similar homes, and a viewing request form.
    </td>
    <td align="center">
      <strong>🧮 Sample mortgage</strong><br>
      A teaching calculator on the home page and on sale listings. Kenyan rates move; this is not a bank offer.
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>💜 Save and compare</strong><br>
      Favourites and up to three homes side by side, stored in <code>localStorage</code>.
    </td>
    <td align="center">
      <strong>🧭 Local guides</strong><br>
      Agent directory with each guide’s homes and a contact link.
    </td>
    <td align="center">
      <strong>♿ Ready to browse</strong><br>
      About page, contact form with Nairobi and Nyali office maps, skip link, and keyboard support.
    </td>
  </tr>
</table>

## Screenshots

Desktop and mobile captures of the live site.

| Home (desktop) | Home (mobile) |
| --- | --- |
| ![Lumina Living home page on desktop](docs/screenshots/home-desktop.jpg) | ![Lumina Living home page on mobile](docs/screenshots/home-mobile.jpg) |

| Listings (desktop) | Listings (mobile) |
| --- | --- |
| ![Lumina Living listings on desktop](docs/screenshots/listings-desktop.jpg) | ![Lumina Living listings on mobile](docs/screenshots/listings-mobile.jpg) |

| Property detail (desktop) | Property detail (mobile) |
| --- | --- |
| ![Amber House property page on desktop](docs/screenshots/property-desktop.jpg) | ![Amber House property page on mobile](docs/screenshots/property-mobile.jpg) |

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js,vercel" alt="HTML, CSS, JavaScript, and Vercel">
</p>

The site is plain HTML, CSS, and JavaScript. There is no build step, framework, or backend. Photos load from Unsplash, maps from OpenStreetMap, and type from Google Fonts.

## Project structure

```text
lumina-homes/
├── index.html              Home page, search, moods, calculator
├── listings.html           Filterable catalogue
├── property.html           Single-home detail view
├── agents.html             Guide directory
├── about.html              Studio story
├── contact.html            Offices, form, and FAQ
├── favicon.svg             Site icon
├── favicon.ico             Fallback icon for browsers that request /favicon.ico
├── css/
│   └── styles.css          Layout, colour, and responsive rules
├── js/
│   ├── data.js             Sample homes, agents, moods, and offices
│   ├── ui.js               Header, footer, cards, saved homes, compare
│   ├── home.js             Home page rendering
│   ├── listings.js         Filters, sorting, and URL state
│   ├── property.js         Gallery, map, viewing form, mortgage
│   ├── agents.js           Agent grid
│   └── contact.js          Contact form and office maps
└── docs/
    ├── banner.svg          Profile and README banner
    ├── social-preview.png  Repository social preview
    ├── live-demo.svg       Live demo button
    └── screenshots/        Live-site captures used in this README
```

<details>
<summary><strong>Getting started</strong></summary>

Clone the repository and serve the folder over HTTP. Opening `index.html` as a `file://` URL can block some browser features, so a local server is the reliable option.

```bash
git clone https://github.com/paulosamo/lumina-homes.git
cd lumina-homes
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Any static server works, including:

```bash
npx --yes serve .
```

No environment variables or install step are required.

</details>

---

<p align="center">
  Built by <a href="https://paulosamo.vercel.app"><strong>Paul Osamo</strong></a><br>
  Paul Nyariki · Android &amp; web developer · Kenya<br>
  <a href="https://github.com/paulosamo">github.com/paulosamo</a>
</p>
