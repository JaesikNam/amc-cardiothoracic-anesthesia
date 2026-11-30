# Cardiothoracic and Vascular Anesthesia — Asan Medical Center

Website of the **Division of Cardiothoracic and Vascular Anesthesia**, Department of
Anesthesiology and Pain Medicine, Asan Medical Center, University of Ulsan College of Medicine
(Seoul, Korea).

**Live site:** <https://amc-ctva.netlify.app/>

## About the site

A single static page in English, with no build step and no dependencies to install:
`index.html` plus five portrait photographs and the two institutional logos in `assets/`.
Open `index.html` in any browser to preview it locally.

| Section | Content |
|---|---|
| Hero | Asan Medical Center and University of Ulsan College of Medicine logos; division, department and institution; headline annual figures |
| 01 About | Clinical scope, research themes and methods, education |
| 02 Research Areas | Cardiovascular & thoracic anesthesia, organ protection & outcomes, patient blood management, ERAS, big data and AI |
| 03 Members | Supervisor & Founder, Director, core faculty, fellows, research staff |
| 04 Alumni | 18 former fellows with their current affiliations |
| 05 Publications | Selected papers, and the full list (2008–2026) with year accordions and a title/journal/year filter |
| 06 Ongoing Trials | Registered clinical trials with registry identifiers |
| 07 Contact | Affiliation, address, telephone, e-mail |

## Updating content

- **Text** — edit `index.html` directly; each section is marked with a comment such as
  `<!-- ============ 03 MEMBERS ============ -->`.
- **Add a member** — copy one `.person` block. With a photo, put `<img src="assets/file.jpg">`
  inside `.ph`; without one, use `<div class="ph ph--mono"><span>XX</span></div>` for initials.
- **Research area tile** — copy one `.area` block and change its icon, number and title.
- **Add a publication** — copy an `<li class="pub">` item into the matching year's
  `<ol class="pub-list">`, and update that year's count in the accordion header (`.py__n`) and
  the "papers" total above the list.
- **Colours and type** — change the `--paper`, `--ink`, `--clay`, `--serif` and `--sans` values
  in `:root` at the top of the file.
- **Logo size** — the `.logo-img[src$="amc-logo.png"]` and `.logo-img[src$="uucm-logo.png"]`
  rules in the header, and `.ftr__logos` in the footer.

## Sources

- Member cards link to each physician's official profile on the Asan Medical Center English
  site.
- Portraits are the images published on those official profile pages. The logos are those of
  Asan Medical Center and the University of Ulsan College of Medicine.
- Publication links resolve through `https://doi.org/…`; bibliographic details follow PubMed
  and Crossref records.
- Trial titles, identifiers and status follow the registry entries at ClinicalTrials.gov and the
  Korea Disease Control and Prevention Agency's CRIS (Clinical Research Information Service).

## Deployment

Published with Netlify from the `main` branch of this repository: a push to `main` builds and
deploys within about a minute at <https://amc-ctva.netlify.app/>. The same branch is also
published with GitHub Pages from the root folder (`Settings → Pages → Deploy from a branch`) at
<https://jaesiknam.github.io/amc-cardiothoracic-anesthesia/>.
