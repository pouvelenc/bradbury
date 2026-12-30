# Commonplace: notes for Claude

A static GitHub Pages site (`pouvelenc/bradbury`) that shows one thing to read each day. It began in December 2026 as a Bradbury challenge (a poem, an essay and a story every day); the repo, URL and localStorage keys keep that name. The owner reads on their phone, ticks pieces as read, rates them 1–5 and can write a note on each. You curate the reading list one month at a time.

## Data files

### `data/readings.csv` (you edit this)
`date,type,lang,title,author,url,source,note`
- `date`: `YYYY-MM-DD`, one row per piece, one piece per day (three per day in December 2026).
- `type`: `paper`, `poem`, `essay` or `story`. Extra pieces of the same type on one day are allowed and show as "bonus".
- `lang`: `en` or `sv`. Swedish pieces get Swedish card labels ("Artikel", "Dikt", "Essä", "Novell", "Av …", "Läs online ↗", "Anteckningar") and a Swedish `note`.
- `url`: where the piece can be read for free online. Check that each URL works and points to the full text, not an excerpt or paywall. If there's no free copy, leave `url` empty and name the book or anthology in `source`.
- `source`: publication and year, e.g. `"The New Yorker, 1948"`. Quote fields that contain commas.
- `note`: one to three sentences shown on the card. Give the context needed to follow the piece (historical, political or biographical). Write in a dry, factual style:
  - Avoid major spoilers: describe the setting or the question, not the outcome or conclusion.
  - Say where a think tank or party-affiliated publication stands.
  - Don't address the reader or refer to their interests, other days or our conversations.
  - Avoid clichés and slogan constructions such as "X meets Y", "X vs Y" or "X: Y".
  - Put reading instructions (e.g. "första kapitlet") in `source`, not here.
- Rows with `Sample entry` in the note are placeholders. Replace them.
- Don't change the date or type of past rows: progress is keyed by `date` + slot (the type, plus `2`, `3`… for bonus pieces in CSV order).

### `data/progress.csv` (the phone writes this; don't hand-edit unless asked)
`date,type,read,rating,updated`, plus `note` if the owner has chosen to share notes. Here `type` is the slot id (`paper`, `poem`, `essay`, `story`, `poem2`…), `read` is 1/0, `rating` is empty or 1–5, and `updated` is an ISO timestamp. The newest `updated` wins when the page merges, so don't hand-edit rows.

The repo is public. Notes therefore stay on the phone unless "Save my notes to GitHub too" is ticked in the settings, and a missing note in the file doesn't mean that none was written.

## Monthly curation

The owner asks something like "curate January". Then:
1. `git pull` (the phone commits progress throughout the month).
2. Join `readings.csv` with `progress.csv` on `date` + slot. Summarise average rating and read rate by type, language, author, period, region, form and source. Note pieces left unread.
3. Propose the next month's list: lean towards what scored well, keep variety (eras, countries, translated work, women and men, forms), and avoid repeating authors too often. Follow the weekly schedule below, with pieces sized to be readable in a sitting. Check every URL and every fact stated in a note.
4. Show the proposal and ask for changes, then append the rows to `readings.csv` in date order and push to `main`. The Pages workflow redeploys automatically.

### Weekly schedule (from January 2027)
One piece per day, which leaves time for books:

| Day | Piece |
|---|---|
| Monday | paper |
| Tuesday | poem in Swedish |
| Wednesday | essay in English |
| Thursday | story in Swedish |
| Friday | poem in English |
| Saturday | essay in Swedish |
| Sunday | story in English |

### The owner's standing preferences
- **Papers:** high-level interpretation and concepts rather than technical results. Quantum information and error correction are of particular interest, but any field will do.
- **Politics:** some political content, particularly economic, and pieces that help in understanding current events. Mix viewpoints (Dagens Arena and Respons, but also Smedjan).
- **Modern texts:** prefer contemporary writing, above all in Swedish, where Litteraturbanken's selection is mostly old. Pieces from before 1900 rated lowest in December 2026.
- **Swedish** means written in Swedish (Finland-Swedish included); older spelling is fine.
- **Interests:** political philosophy, natural philosophy and the foundations of physics (degrees in physics and CS). Favourite authors: Ishiguro, Lem, Borges, Le Guin, Tegmark, Ted Chiang. Favourite essay: Orwell's "Politics and the English Language". Still keep a broad range of topics and styles.
- **Favourites' famous works:** prefer lesser-known or uncollected pieces by favourite authors; their best-known works are probably already read.
- **Availability:** mostly legitimate free online texts. Book-only pieces were seldom read in December 2026, so use them rarely. The owner can borrow from the KTH Library, which is useful for contemporary Swedish writing. Mark such rows "Finns på KTH-biblioteket" in `source`.
- **Gender balance:** aim for a fairly even split. December 2026 was 43% women, up from a first draft of 27%.
- **Paywalls:** New Yorker paywalled links are acceptable.
- **Length:** at most 30–45 minutes on weekdays; longer pieces on weekends.

### Sourcing tips
- **Litteraturbanken:** has a JSON API that lists works and their parts (titles plus start pages), giving direct links like `…/författare/<id>/titlar/<titlepath>/sida/<page>/etext`. Example query: `https://litteraturbanken.se/api/list_all/etext?filter_and={"main_author.authorid":"BoyeK"}&include=title,titlepath,parts,pages`. The site returns 200 for any path, so check links against the API, not with HTTP status.
- **Modern Swedish essays, free in full:** Respons (`tidskriftenrespons.se`), Dagens Arena (`/essa/`), Smedjan (`timbro.se/smedjan`) and Sans (`fritanke.se/sans/`, one page per issue: `sans-nr-4-2026/`). DN is paywalled; Fronesis and Ny Tid block scripts.
- **Modern Swedish poems:** Lyrikline has text and recordings with source credits.
- **Modern Swedish stories** are the hardest to find free. What has worked: authors' own sites (Khemiri), SelmaStories, and Litteraturbanken's few late collections (Erik Andersson 1993, Arne Sand, Astrid Lindgren's stories for adults). Novellix's "finalistbidrag" are by school pupils.
- **Papers:** arXiv and PubMed Central.
- **Wikisource:** rate-limits fast requests. Use a descriptive User-Agent and wait several seconds between requests. Some titles are version or index pages; link the specific edition.
- **Sveriges Radio OBS essays:** audio only, with no transcript.
- **KTH Library catalogue (Primo):** has a guest search:
  - Get a token from `https://kth-ch.primo.exlibrisgroup.com/primaws/rest/pub/institution/46KTH_INST/guestJwt?isGuest=true&lang=sv&targetUrl=&viewId=46KTH_INST:46KTH_VU1_L`.
  - Search `…/primaws/rest/pub/pnxs?q=any,contains,<query>&vid=46KTH_INST:46KTH_VU1_L&tab=Everything&scope=MyInstitution&inst=46KTH_INST&limit=5` with header `Authorization: Bearer <token>`.
  - `delivery.availability` shows `available_in_library` for shelf copies.
  - KTH holds little Swedish fiction, but some contemporary essays and novels.
- **Bot-blocked sites:** Poetry Foundation, NYT, The Atlantic and PNAS often block scripts but work in a browser.

## Code

- `lib.js`: pure functions (CSV parsing, dates, slot ids, progress merging) with no DOM, so they can be tested in Node by copying to `.mjs`.
- `app.js`: rendering, navigation (`#YYYY-MM-DD` hash), localStorage cache and GitHub Contents API sync (GET for sha, merge, then PUT, retrying on 409/422). Typing a note never re-renders the card, and background renders skip the cards while a note has focus.
- The deploy workflow copies only the site files into `_site`. Add any new site file to its `cp` line.
