# nmartinezucb.github.io

The homepage for **mrmartinez.org**: a link-in-bio style page where students, seniors, and families can find college advising resources.

## Changing the links

The page reads its links from the Google Sheet **Homepage links** in the "Mr Martinez Web" Drive folder. Add a row and it shows up on the next page load. Columns: Title, URL, Note, Section, Audience (`students`, `seniors`, `families`, comma separated, blank for everyone), Featured (`yes` for a gold button at the top).

The sheet must be shared as "Anyone with the link: Viewer". If it can't be loaded, the page falls back to the copy in `links.js`.

## Workshops

The **chworkshops** tab of the same sheet drives the "Upcoming workshops" cards under the title. Columns: Serving Grade, Date, Time, Location, Event Title, Link to Slides. The page shows the next workshop for each grade (9th to 12th). "See future workshops" (mrmartinez.org/#future-workshops) lists every upcoming one. After a workshop's date passes, it moves to the "Past workshop slides" view (mrmartinez.org/#past-workshops, opened by the "View past workshop slides" button), linking to the Link to Slides column. If the tab is renamed, update `EVENTS_TAB` in `links.js`.

## Side projects

These are their own repos, served under this domain by GitHub Pages:

- `/college-support/` — the support ticket system ([repo](https://github.com/nmartinezucb/college-support))
- `/decision-day-2026/` — the Decision Day map ([repo](https://github.com/nmartinezucb/decision-day-2026))

Each one needs GitHub Pages turned on in its own repo (Settings → Pages → deploy from `main`).

## Nursing programs (`/nursing/`)

`nursing/index.html` turns the "[DCAC/EAOP] Nursing Programs for High School Students" sheet into a step-by-step picker: choose a school, then "high school student" or "transfer student", and only the matching columns show. It reads the sheet's first tab live, so text edits show up on the next page load. Hyperlinks inside cells can't be read live, so the buttons (cost details, school pages) come from the saved copy in `nursing/programs.js`; ask Claude to regenerate it when links change. `nursing/styles.css` is a copy of the main stylesheet plus the picker styles.
