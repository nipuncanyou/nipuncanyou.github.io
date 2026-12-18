# Nipun Anand personal site

Single-file static site served by GitHub Pages from this repo (`main` branch). Everything lives in `index.html`: HTML, CSS and JS inline, no build step.

## Versions
- `main`: current design, an editorial chess-bulletin look. White paper, ink #141414, board green #769656 and cream #eeeed2, deep felt green #2f4a2c bands, one red accent #d6301f (the chess clock flag). Fonts: Gloock for headings, Geist for body, Geist Mono only for chess notation and dates, Noto Sans Symbols 2 for chess pieces.
- `v1-bold-poster` branch: the previous Milky Way-inspired poster version (cobalt, yellow, orange, hard shadows, tilts). Keep it, never delete it.

## Page structure (top to bottom)
1. Sticky nav with "Message me" (LinkedIn) and a red scroll-progress bar
2. Hero: name, "I keep asking why.", live board playing the Ruy Lopez (8 moves) beside a scoresheet, ends on "Your move." and loops
3. What I'm building: 4 rows linking out: School Sports League (schoolsportsleague.org), STRR (strr.in), Where FIDE Ratings Miss (report), MUIF (LinkedIn search link until the real page URL is known)
4. Figures band: 2,800+ cups of STRR sold, top 0.1% Chess.com, 1 of 6 from 350+ for MUIF, AIM
5. How I think: 4 points
6. Chess first: Arena titles, FIDE rating chart (1452 > 1692 > 1697), results table, Chess Cards link
7. Moves I've made: expandable work history, newest first (setup / what I did / what came of it). Fund manager and copywriter are starred as proudest.
8. Off the board: why Masters' Union, pickleball
9. Contact: "Your move.", LinkedIn, copy-email button

Content lives in JS arrays near the bottom of `index.html`: `P` (projects), `S` (figures), `W` (how I think), `R` (rating points), `RS` (results), `J` (work history).

## Copy rules
- No em dashes. Plain sentences that end on a fact, no "most people do X, I did Y" setups or closing morals.
- Never invent or round up a number, title or result. Ask Nipun when unsure.
- Arena titles are Chess.com online titles, always say so. Peak FIDE is 1697.
- Do not list a FIDE arbiter qualification (he doesn't have one).
- Do not show: Liminale, Last Seen, the commute.
- School Sports League copy follows the SSL Copy Bible: "the founding edition", "50 of India's top schools", "Centre for Sports Excellence, Bengaluru", 9 to 12 January 2027, "Baton of Pride".

## Open items
- MUIF LinkedIn page URL (currently a LinkedIn search link)
- STRR Instagram link
- School Sports League internship start date
- Portfolio wording: resume says seven figures; Nipun has mentioned eight across three clients. Use seven unless he confirms with a figure.

## Design checks before pushing
- Works at 390px and 1200px with no sideways scroll
- prefers-reduced-motion turns animations off
- Render and look at it (Playwright) before committing
