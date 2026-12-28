# JAST Media: The B2B Distributor Playbook

**Scale your business. Keep your ERP.**

A landing page where distributors can download the JAST Media playbook, see real client results, and book a call with our commercial team.

**[View the live page](https://jast-b2b-playbook.vercel.app)** · **[Open the playbook (PDF)](assets/playbook/JAST_Media_Legacy_ERP_200_Distributors.pdf)**

![The landing page hero on desktop](screenshots/desktop/01-hero.png)

## Executive summary

| | |
|---|---|
| **What it is** | One landing page built around a 43-page playbook for B2B distributors |
| **Who it is for** | Distributors that want to sell online without replacing their ERP |
| **Main action** | Download the playbook |
| **Second action** | Book a 30-minute call with Tiffany Bless |
| **Proof** | Seven real distributor case studies |
| **Where it will live** | `https://www.jastmedia.com/b2b-distributor-playbook/` |
| **Status** | Design complete. Ready to be built in WordPress. |

## How the page works

| Step | Section | What the visitor gets |
|---|---|---|
| 1 | **Hero** | The promise, who presents it, and the download button |
| 2 | **Case studies** | Seven clients, each with one clear result |
| 3 | **Inside this playbook** | The eight parts of the playbook; each one opens the PDF at its page |
| 4 | **Meet the team** | Tiffany Bless and her live calendar |
| 5 | **Footer** | The standard JAST Media contact details and links |

Every section is explained, with desktop and mobile screenshots, in the **[Page Guide](PAGE-GUIDE.md)**.

## What is in this repository

| Item | What it is for |
|---|---|
| [`assets/`](assets/) | **Every file the page uses**: logos, case study images, team photo, icons, and the PDF |
| [`screenshots/`](screenshots/) | Each section on desktop (1440 px) and mobile (390 px) |
| [`index.html`](index.html) | The complete page: content, styles, and behavior in one file |
| [`PAGE-GUIDE.md`](PAGE-GUIDE.md) | Section-by-section guide, and what to do when building it |
| [`SEO.md`](SEO.md) | Page name, URL, title, description, keywords, and sitemap list |

```
assets/
├── case-studies/   7 client images
├── icons/          2 language flags
├── logos/          JAST Media logo, color and white
├── playbook/       The 43-page PDF
└── team/           Tiffany Bless photo
```

## For the web team

1. Create the page in WordPress at `/b2b-distributor-playbook/`.
2. Use the website's **existing** header and footer.
3. Rebuild sections 1 to 4 to match the [live page](https://jast-b2b-playbook.vercel.app).
4. Upload the files from [`assets/`](assets/).
5. Apply the settings in [SEO.md](SEO.md).
6. Complete the [launch checklist](PAGE-GUIDE.md#launch-checklist).

To preview the page, download this repository and open `index.html` in a browser. There is nothing to install.

## Author

Santiago Careaga, December 2026.

Logos, photography, and client images belong to JAST Media and their respective owners.
