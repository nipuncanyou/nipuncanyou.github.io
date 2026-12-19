# Nipun Anand personal site

Single-file static site served by GitHub Pages from this repo (`main` branch). Everything lives in `index.html`: HTML, CSS and JS inline, no build step.

## Versions
- `main`: the bold poster design (cobalt background, sun yellow #ffd84d, orange, navy ink #11143a, hard offset shadows, tilted cards, hazard-stripe dividers). Fonts: Archivo for headings, Inter for body. Restored as the live design on 2026-12-20 because Nipun preferred it.
- `v1-bold-poster` branch: same poster design, kept in step with main. Keep it, never delete it.
- `v2-chess-bulletin` branch: the editorial chess-bulletin redesign (white paper, board green and cream, red accent, Gloock/Geist), with the same content. Nipun did not like it as the live look. Keep it, never delete it.

## Page structure (top to bottom)
1. Sticky nav with "Message me" (LinkedIn) and a scroll-progress bar
2. Hero: "I keep asking why.", LinkedIn and "See what I'm building" buttons, illustrated tilted chessboard ("Your move") with a white king and labelled squares linking to Chess, FIDE paper, STRR, Chess Cards, MUIF and SSL
3. What I'm building: 4 rows linking out: School Sports League (schoolsportsleague.org), STRR (strr.in), Where FIDE Ratings Miss (report), MUIF (linkedin.com/company/masters-union-investment-fund)
4. Figures band: 2,800+ cups of STRR sold, top 0.1% Chess.com, 1 of 6 from 350+ for MUIF, AIM
5. How I think: 4 points
6. Chess first: Arena titles, FIDE rating chart (1452 > 1692 > 1697), results table, Chess Cards link
7. Moves I've made: expandable work history, newest first (setup / what I did / what came of it). Fund manager and copywriter are starred as proudest.
8. Off the board: why Masters' Union, pickleball
9. Contact: "Let's talk", LinkedIn, copy-email button, GitHub, FIDE profile, STRR on Instagram (@strr.coffee)

Content lives in JS arrays near the bottom of `index.html`: `P` (projects), `S` (figures), `W` (how I think), `R` (rating points), `RS` (results), `J` (work history).

## Copy rules
- No em dashes. Plain sentences that end on a fact, no "most people do X, I did Y" setups or closing morals.
- Never invent or round up a number, title or result. Ask Nipun when unsure.
- Arena titles are Chess.com online titles, always say so. Peak FIDE is 1697.
- Do not list a FIDE arbiter qualification (he doesn't have one).
- Do not show: Liminale, Last Seen, the commute.
- School Sports League copy follows the SSL Copy Bible: "the founding edition", "50 of India's top schools", "Centre for Sports Excellence, Bengaluru", 9 to 12 January 2027, "Baton of Pride".

## Open items
- School Sports League internship start date
- Portfolio wording: resume says seven figures; Nipun has mentioned eight across three clients. Use seven unless he confirms with a figure.

## Design checks before pushing
- Works at 390px and 1200px with no sideways scroll
- prefers-reduced-motion turns animations off
- Render and look at it (Playwright) before committing
