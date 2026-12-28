# Page Guide

What each section says, what it does, and which files it uses.
The [live page](https://jast-b2b-playbook.vercel.app) is the reference for design and behavior.

1. [Hero](#1-hero)
2. [Case studies](#2-case-studies)
3. [Inside this playbook](#3-inside-this-playbook)
4. [Meet the team](#4-meet-the-team)
5. [Header and footer](#5-header-and-footer)
6. [Design basics](#design-basics)
7. [What to complete in WordPress](#what-to-complete-in-wordpress)
8. [Launch checklist](#launch-checklist)

---

## 1. Hero

**Purpose:** state the promise and get the download.

| Element | Content |
|---|---|
| Label | The B2B Distributor Playbook |
| Headline | Scale your business. Keep your ERP. |
| Subtitle | 5 strategies to sell smarter, get found and scale online. |
| Support line | From the agency that's connected **200+ distributors**. |
| Presented by | Brian Peterson, CEO, JAST Media |
| Date | December 22, 2026 |
| Button | **Download the Playbook**, opens the PDF |
| Cover card | Also opens the PDF. It is built in code, not an image. |

**Files:** [playbook PDF](assets/playbook/JAST_Media_Legacy_ERP_200_Distributors.pdf) · [JAST Media logo](assets/logos/jast-media-logo.webp)

| Desktop | Mobile |
|---|---|
| ![Hero, desktop](screenshots/desktop/01-hero.png) | ![Hero, mobile](screenshots/mobile/01-hero.png) |

## 2. Case studies

**Purpose:** prove it with real clients.

**Title:** Strategy that shapes what's next from Brian Peterson.

| # | Client | Result shown | Image | JAST Media case study |
|---|---|---|---|---|
| 1 | Advanced Hardware Supply | +29% online orders, year 2 vs year 1 | [file](assets/case-studies/advanced-hardware-supply.png) | [link](https://www.jastmedia.com/case-studies-advanced-hardware-supply/) |
| 2 | Kraftsman Cabinetry | 24+ pricing structures, one storefront | [file](assets/case-studies/kraftsman-cabinetry.png) | [link](https://www.jastmedia.com/case-study-kraftsman-cabinetry/) |
| 3 | LA Grinding | 39,500+ orders through one workflow | [file](assets/case-studies/la-grinding.png) | [link](https://www.jastmedia.com/case-study-la-grinding/) |
| 4 | W.J. Grosvenor | 60.8% better average search position | [file](assets/case-studies/wj-grosvenor.png) | [link](https://www.jastmedia.com/wj-grosvenor-ai-search-visibility/) |
| 5 | Surface Edge | 57.2% better sitewide search position | [file](assets/case-studies/surface-edge.png) | [link](https://www.jastmedia.com/google-search-visibility-for-better-rankings/) |
| 6 | SLCC Flooring | 300%+ reported monthly traffic growth | [file](assets/case-studies/slcc-flooring.png) | [link](https://www.jastmedia.com/flooring-marketing-slcc-case-study/) |
| 7 | American Warehouse | 301 website inquiries in a year | [file](assets/case-studies/american-warehouse.png) | [link](https://www.jastmedia.com/a-better-way-to-pack-a-marketing-plan-american-warehouse-x-jast-media/) |

**Behavior:** two cards at a time on desktop, with arrows and dots. On mobile, one card at a time by swiping, with dots.

**Change at launch:** in the mockup, each card opens the client's own website. On jastmedia.com, each card should open the JAST Media case study listed above.

| Desktop | Mobile |
|---|---|
| ![Case studies, desktop](screenshots/desktop/02-case-studies-carousel.png) | ![Case studies, mobile](screenshots/mobile/02-case-studies-carousel.png) |

## 3. Inside this playbook

**Purpose:** show what is in the PDF and let visitors jump to the part they need.

| Section | Description | Opens PDF at page |
|---|---|---|
| The case for change | Why consumer ecommerce playbooks fail distributors | 4 |
| The bridge strategy | Results, plus the stack behind every case study | 7 |
| Part 1 · Sync what you already have | ERP stock, pricing and accounts online | 10 |
| Part 2 · Price it like your reps do | Negotiated pricing, portals and job POs | 18 |
| Part 3 · Kill the paperwork | Order workflows your team will actually use | 24 |
| Part 4 · Get found first | Google, AI search and every branch | 29 |
| Part 5 · Arm the channel | Sales assets, visualizers and 90-day plans | 36 |
| The 15-point site audit | Score your own site in minutes | 42 |

**Button:** "Start with Part 1" opens page 10.

**How the links work:** add `#page=10` to the end of the PDF address. Some browsers ignore this and open the PDF at page 1.

| Desktop | Mobile |
|---|---|
| ![Inside this playbook, desktop](screenshots/desktop/03-inside-this-playbook.png) | ![Inside this playbook, mobile](screenshots/mobile/03-inside-this-playbook.png) |

## 4. Meet the team

**Purpose:** turn interest into a conversation.

| Element | Content |
|---|---|
| Person | Tiffany Bless, Vice President of Client Relations & Marketing |
| Photo | [file](assets/team/tiffany-bless.jpg) |
| LinkedIn | [Tiffany's profile](https://www.linkedin.com/in/tiffany-bless-52047a77/) |
| Calendar | [30-minute call on Calendly](https://calendly.com/tiffany-bless/30min), embedded in the page |
| Backup link | "Open Tiffany's booking calendar," in case the calendar does not load |

**Behavior:** the calendar sits on the right on desktop and below the bio on mobile. The cookie notice inside the calendar comes from Calendly.

| Desktop | Mobile |
|---|---|
| ![Meet the team, desktop](screenshots/desktop/04-meet-the-team.png) | ![Meet the team, mobile](screenshots/mobile/04-meet-the-team.png) |

## 5. Header and footer

Use the ones already on jastmedia.com. The mockup versions are there only to show the page in context.

| Desktop | Mobile |
|---|---|
| ![Footer, desktop](screenshots/desktop/05-footer.png) | ![Footer, mobile](screenshots/mobile/05-footer.png) |

Full page: [desktop](screenshots/desktop/00-full-page.png) · [mobile](screenshots/mobile/00-full-page.png)

---

## Design basics

| Item | Value |
|---|---|
| Fonts | Montserrat (main) and Poppins (menu), from Google Fonts |
| Navy | `#0A1933` |
| Cyan | `#08AEEA` |
| Content width | 1180 px |
| Tablet layout | 1100 px and below |
| Mobile layout | 720 px and below |

## What to complete in WordPress

The mockup is a design reference. These items are intentionally left for the final build:

- **Menu, search, and language flags** are visual only, and the mobile menu button does not open. The website's own header covers all of them.
- **"Do Not Sell or Share My Personal Information"** points to the homepage. The website's own footer has the correct behavior.
- **Case study cards** need the links listed in [section 2](#2-case-studies).
- **Search settings** in the mockup are not final. Use [SEO.md](SEO.md).

## Launch checklist

- [ ] The page is live at `/b2b-distributor-playbook/`
- [ ] It matches the live mockup on desktop, tablet, and mobile
- [ ] Both download links open the PDF
- [ ] The eight playbook sections and "Start with Part 1" open the PDF
- [ ] The carousel works, and each card opens the right case study
- [ ] The calendar loads, and the backup link works
- [ ] Header, footer, and phone number work
- [ ] The settings in [SEO.md](SEO.md) are applied
