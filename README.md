# Lumina Homes

Lumina Living is a static real estate showcase for a small Kenyan desk. Visitors can search sample homes to buy or rent in Nairobi, on the coast, and in Nanyuki, then save, compare, and send a viewing request that stays in the browser.

**Live demo:** [https://lumina-homes-beta.vercel.app](https://lumina-homes-beta.vercel.app)

The listings, prices, and people on the site are demonstration content. Forms do not email a real office.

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

## Features

- Home search by place, offer, type, and town, with shortcuts for Karen, rentals, the coast, and homes under KES 20M
- Mood browsing: garden, city, ocean, highland, and family
- Neighbourhood cards for streets such as Karen, Westlands, Kilimani, Nyali, Diani Beach, and Nanyuki
- Filterable listings with sort, budget slider, active-filter chips, and shareable query strings
- Property pages with photo gallery, lightbox, amenities, OpenStreetMap pin, similar homes, and a viewing request form
- Sample mortgage calculator on the home page and on sale listings
- Save favourites and compare up to three homes, stored in `localStorage`
- Agent directory with each guide’s homes and a contact link
- About page and contact form with Nairobi and Nyali office maps
- Responsive layout, skip link, and keyboard support for menus, compare, and the photo lightbox

## Tech stack

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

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
    └── screenshots/        Live-site captures used in this README
```

## Run locally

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

## Author

**Paul Nyariki**

- Portfolio: [https://paulosamo.github.io](https://paulosamo.github.io)
- GitHub: [https://github.com/paulosamo](https://github.com/paulosamo)
