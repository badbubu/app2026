# 3D-BioInfo-PT Annual Meeting 2026 · app

Mobile web app for the meeting (22 December 2026, Biblioteca Victor de Sá, Lisbon) and the Enhanced Sampling workshop (21 December 2026): programme, book of abstracts, keynote speakers, venue information and the votes for the best oral presentation and the best poster.

Served with GitHub Pages at https://badbubu.github.io/app2026/

- `index.html` – the app
- `abstracts.json` – book of abstracts data (O1–O11, P1–P23)
- `book_of_abstracts_2026.pdf` – printable book of abstracts
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` – home screen icon
- The vote is sent to a Google Apps Script web app; paste its `/exec` URL in `VOTE_URL` in `index.html`.
