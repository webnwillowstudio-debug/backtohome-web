# BACK TO HOME — Website

Global Resources | A Stronger Kerala

Static website (HTML + CSS + vanilla JS). No build step or framework needed.
Open `index.html` in a browser, or upload the folder to any host (Vercel, Netlify, cPanel, GitHub Pages).

## Pages
| File | Page |
|---|---|
| index.html | Home: vision, mission and core values first, then the movement, opportunities, initiatives, case study, WhatsApp community, network/news, CTA |
| case-study.html | Business Case Study form (goals, challenges, the one problem to solve first), printable / save as PDF |
| about.html | About Us: vision, mission, why it matters, core values |
| programs.html | Our Initiatives: what we do, how it works, programmes with filters |
| program.html | Programme detail (`program.html?id=pravasi-launchpad`) |
| network.html | Our Network: founders, advisory board, coordinators, ambassadors, members, partners, mentors |
| opportunities.html | Opportunities: employment, business, investment, collaboration, sectors |
| news.html | News & Events: activities, meetings, updates, events (sample posts) |
| contact.html | Contact details, enquiry / membership form (`?topic=membership`), FAQ |
| apply.html | Become a Member: 3-step application |
| privacy.html | Privacy Policy |
| 404.html | Not-found page |

## Edit content
- **Programs & mentors:** `assets/js/data.js` (DEMO content: replace mentors, fees and dates with real ones)
- **Colours / fonts:** top of `assets/css/style.css` (`--green #0F3D2A`, `--gold #C9A24B`)
- **Logo:** `assets/img/logo.png` (boat logo, transparent, for light backgrounds), `logo-light.png` (white text, for dark backgrounds), `logo-mark.png` (boat icon), `favicon.png`, `apple-touch-icon.png`
- **WhatsApp Community link:** set `WA_URL` at the top of `src/build.py`, then run `python src/build.py`
- **Case study form:** set `data-endpoint` on `<form id="case-form">` in `src/pages/case-study.html`
- **Contact details:** placeholders marked `REPLACE` in `src/partials/footer.html` and `src/pages/contact.html`
- **Contact form:** set `data-endpoint` on `<form id="contact-form">` in `contact.html`

## Receive form submissions
In `apply.html` set `data-endpoint="https://formspree.io/f/XXXX"` (or your own API / Google Apps Script URL) on `<form id="apply-form">`.
Submissions are POSTed as JSON.

## Header, footer and pages
The pages are generated from `src/` (shared header/footer partials) with `python3 src/build.py`.
You can also edit the final HTML files directly.
