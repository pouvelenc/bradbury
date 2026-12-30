# Commonplace

One thing to read every day, picked by hand: papers, poems, essays and short stories in English and Swedish. A commonplace book is a notebook in which readers copied passages and wrote down their thoughts.

The site began in December 2026 as a Bradbury challenge, with a poem, an essay and a short story every day.

**Site:** https://pouvelenc.github.io/bradbury/

The page shows today's reading, based on your phone's date. Use ‹ › or swipe to move between days. For each piece you can tick **Read** and give it 1–5 stars. Tapping the current star again clears the rating. The box below is for your own notes. The calendar at the bottom shows what you've read this month.

## Setup on your phone (once)

1. **Create a token** at <https://github.com/settings/personal-access-tokens/new> (fine-grained token):
   - *Token name:* `bradbury-phone`
   - *Expiration:* up to a year (you'll paste a new one when it expires)
   - *Repository access:* **Only select repositories**, then pick `pouvelenc/bradbury`
   - *Permissions:* **Contents: Read and write**. Leave everything else at *No access*.
2. Open the site on your phone, tap the gear icon, paste the token and tap **Save token**.
3. **Add to Home Screen** (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen). It then opens full-screen like an app.

Without a token everything still works, but ticks and ratings stay only in that browser.

## Notes

Notes are saved on the phone only, because this repo is public. To keep them in the repo as well, tick **Save my notes to GitHub too** in the settings. Anyone can then read them, also in the file's history after you turn it off. **Export CSV** in the settings downloads everything, including the notes.

## How saving works

- Every tap and note is saved on the phone straight away, so the page works offline.
- A couple of seconds later the page commits the change to [`data/progress.csv`](data/progress.csv) in this repo, with commit messages like `progress: 2026-12-03 poem ✓ ★4`.
- If you're offline, it syncs the next time the page is open and online.
- The token is stored only in your phone's browser storage. To revoke it, delete it on GitHub.

## Files

| File | What it is |
|---|---|
| `data/readings.csv` | The reading list: `date,type,lang,title,author,url,source,note`, one row per piece (`lang` is `en` or `sv`). |
| `data/progress.csv` | Your ticks and ratings: `date,type,read,rating,updated`, and `note` if you share your notes. Written by the page. |
| `index.html`, `style.css`, `app.js`, `lib.js` | The page. No build step, no dependencies. |
| `fonts/` | Redaction font files (woff2) and their licence. |
| `.github/workflows/pages.yml` | Deploys to GitHub Pages on every push to `main` (except progress-only commits). |

## Design

Set in [Redaction](https://www.redaction.us/) by MCKL (Forest Young and Jeremy Mickel) for Titus Kaphar and Reginald Dwayne Betts, used under the SIL Open Font License ([`fonts/OFL.txt`](fonts/OFL.txt)). The masthead uses the slightly worn "Redaction 10" grade. The colours are newsprint and ink with the Fairphone 6 Forest Green (`#2a544e`); dark mode uses the phone's darker frame green with grey accents.

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```
