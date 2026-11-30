# Cardiothoracic and Vascular Anesthesia — Asan Medical Center

Website of the **Section of Cardiothoracic and Vascular Anesthesia**, Department of
Anesthesiology and Pain Medicine, Asan Medical Center, University of Ulsan College of Medicine
(Seoul, Korea).

**Live site:** <https://jaesiknam.github.io/amc-cardiothoracic-anesthesia/>

## About the site

A single static page in English, with no build step and no dependencies to install:
`index.html` plus five portrait photographs in `assets/`. Open `index.html` in any browser to
preview it locally.

| Section | Content |
|---|---|
| Hero | One-line identity and headline annual figures |
| 01 The Section | Overview; cardiac, thoracic and cardiac-intervention anesthesia; research and policy; education and collaboration |
| 02 Identity & Mission | Clinical excellence → the questions it raises → research and education; better patient outcomes, higher patient safety |
| 03 Practice Areas | Cardiovascular & thoracic anesthesia, organ protection & outcome, patient blood management, ERAS, big data and AI |
| 04 Members | Supervisor & Founder, Director, core faculty, fellows, research staff |
| 05 Alumni | Former fellows with their current affiliations |
| 06 Publications | Selected papers, and the full list (2008–2026) with year accordions and a title/journal/year filter |
| 07 Ongoing Trials | Registered clinical trials with registry identifiers |
| 08 Contact | Affiliation, address, telephone, e-mail |

## Updating content

- **Text** — edit `index.html` directly; each section is marked with a comment such as
  `<!-- ============ 04 MEMBERS ============ -->`.
- **Add a member** — copy one `.person` block. With a photo, put `<img src="assets/file.jpg">`
  inside `.ph`; without one, use `<div class="ph ph--mono"><span>XX</span></div>` for initials.
- **Add a publication** — copy an `<li class="pub">` item into the matching year's
  `<ol class="pub-list">`, and update that year's count in the accordion header (`.py__n`) and
  the "papers" total above the list.
- **Colours and type** — change the `--paper`, `--ink`, `--clay`, `--serif` and `--sans` values
  in `:root` at the top of the file.

## Sources

- Member cards link to each physician's official profile on the Asan Medical Center English
  site.
- Portraits are the images published on those official profile pages.
- Publication links resolve through `https://doi.org/…`; bibliographic details follow PubMed
  and Crossref records.
- Trial titles, identifiers and status follow the registry entries at ClinicalTrials.gov and the
  Korea Disease Control and Prevention Agency's CRIS (Clinical Research Information Service).

## Deployment

Published with GitHub Pages from the `main` branch, root folder
(`Settings → Pages → Deploy from a branch`). A push to `main` is live within about a minute;
progress is visible under the repository's **Actions / Pages** build history.
