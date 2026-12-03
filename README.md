# Dwindle

A single-player trivia game. The whole game is one static file, `index.html`. There is no build step and no server code.

Dwindle is created and owned by Kasen Saeger (© 2026). The site is only being hosted here, with permission. Please keep the copyright notice in the page and do not copy or reuse the game without asking.

## What the site needs
- Serve `index.html` from the site root (dwindle.us). Any static host works.
- The daily challenge is picked by date in the browser, so every player sees the same 7 questions each day. Nothing on the server has to run.
- Questions come from Open Trivia DB (CC BY-SA 4.0). The credit is on the start screen, so keep it.
- Fonts load from Google Fonts (VT323).

## How to update the live site
When the game changes, `index.html` in this repo gets replaced with the new version. After that, the live site needs the new file:

- **If the server pulls from this repo automatically** (GitHub Pages, Netlify, Vercel, Cloudflare Pages, or a deploy script): nothing else to do. The site updates after the new `index.html` is committed.
- **If the server does not pull automatically**: copy the new `index.html` from this repo to the site's web folder, replacing the old one. Or run `git pull` in that folder if it is a clone of this repo.

Notes for whoever runs the server (fill in):
- Where the site is hosted: ______
- Command or steps to update: ______

## Daily questions
The daily schedule only ever adds new questions at the end, so old days never change when questions are added. Do not reorder or delete questions in the built-in list.
