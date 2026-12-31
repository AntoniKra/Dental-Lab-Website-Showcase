<div align="center">

# Dental Lab Website

**A website with a custom owner's panel for a one-person dental lab in Poland,<br/>made for dental practices and patients.**

![Status](https://img.shields.io/badge/status-before_launch-d97706?style=flat-square)
![Role](https://img.shields.io/badge/role-solo_project-1f6feb?style=flat-square)
![Tests](https://img.shields.io/badge/tests-77_E2E_scenarios_%2B_26_smoke-2ea44f?style=flat-square)

### [Open the preview](https://antonikra.github.io/pracownia-podglad/)

<sub>Temporary static copy, hidden from search engines (noindex). The panel is not part of it.</sub>

</div>

<p align="center"><img src="screenshots/demo.webp" alt="Home page, list of services and the transition to a service page" width="840"></p>

## About

A real client project for a family business. The website has one main goal: a phone call from a dental practice or a patient. The panel lets the owner change photos, opening hours and contact details himself, from his phone.

## Screenshots

**Desktop**

| Services | Gallery |
|:-:|:-:|
| <img src="screenshots/desktop-services.webp" width="430" alt="List of services on desktop"> | <img src="screenshots/desktop-gallery.webp" width="430" alt="Gallery on desktop"> |

**Phone**

| Home | Service page | Gallery | Contact |
|:-:|:-:|:-:|:-:|
| <img src="screenshots/mobile-home.webp" width="200" alt="Home page on a phone"> | <img src="screenshots/mobile-service.webp" width="200" alt="Service page on a phone"> | <img src="screenshots/mobile-gallery.webp" width="200" alt="Gallery on a phone"> | <img src="screenshots/mobile-contact.webp" width="200" alt="Contact page on a phone"> |

**Owner's panel**

| Whole site at a glance | Framing a photo | Photos | Opening hours |
|:-:|:-:|:-:|:-:|
| <img src="screenshots/panel-home.webp" width="200" alt="Panel: site overview"> | <img src="screenshots/panel-framing.webp" width="200" alt="Panel: framing a photo for phone and desktop"> | <img src="screenshots/panel-photos.webp" width="200" alt="Panel: photo gallery"> | <img src="screenshots/panel-hours.webp" width="200" alt="Panel: opening hours and holidays"> |

## Tech stack

| Area | Technologies |
|---|---|
| **App** | Next.js 16 (App Router), React 19, TypeScript |
| **CMS and data** | Payload CMS 3, SQLite (libSQL), database migrations |
| **Interface** | Plain CSS, scroll-driven animations, Web Animations API, Lenis |
| **Images** | sharp, WebP, `srcset` |
| **Tests** | Playwright, axe-core, Node.js test runner, GitHub Actions |
| **Deployment** (prepared, not live yet) | Docker Compose, Caddy with HTTPS, nightly backups |
| **Tools** | Figma, Claude Code, Codex |

## What I did

- **Website** – 11 pages in Polish, from content and visual direction to the finished interface.
- **Owner's panel** – every photo spot on the site can be changed and framed with a phone and desktop preview; deleted photos go to a bin and can be restored.
- **Photos** – each upload is saved in four WebP sizes. The panel shrinks photos on the phone first, so their location data never leaves it.
- **Transitions** – the clicked service's name and photo travel to the next page (FLIP technique), and all motion respects *reduce motion*.
- **SEO** – a separate title and description for every page, structured data (`LocalBusiness`, `WebSite`, `BreadcrumbList`) and a sitemap.
- **Tests** – 77 Playwright scenarios set up for phone and desktop screens plus 26 smoke tests, run on every push. They include accessibility scans with axe-core.

## Technical decisions

**1. Payload CMS inside the Next.js app instead of a hosted CMS**<br/>
The website, panel, API and database are one project on one server, with no CMS subscription. The cost is that backups and updates are my job, so Docker Compose includes a nightly backup service.

**2. A separate panel for the owner**<br/>
The standard Payload admin shows more than one non-technical person needs. The owner gets a few phone-first screens built on the same data and accounts. Every save runs with his own permissions, so the simpler panel is not a way around the access rules.

**3. Static pages refreshed after each save**<br/>
The content changes rarely, so pages are generated in advance and load without waiting for the database. Saving in the panel refreshes them, and a new photo is there on the next visit without rebuilding the project.

## Known limits and next steps

- The website is not live yet. The server setup is ready but has not run in production.
- Automated tests run in Chromium only, so Safari on the iPhone is checked by hand.
- Next: the lab's own domain, the last missing photos and the launch.

## Source code

> [!NOTE]
> The source code is private because this is a client project. I'm happy to walk through the code and architecture during an interview – reach me on [LinkedIn](https://www.linkedin.com/in/antoni-krawczyk-62224539a).

<p align="center"><sub>The interface is in Polish. Photos and lab details belong to the lab, please don't reuse them.</sub></p>
