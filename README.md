# Sound Studio

Stages 1 and 3 of the **Learning Folk** reading path: letter sounds and blending for early readers, in a parent's own voice.

- Teaches the 26 letter sounds in the Mini-Book Maker Tier 1 order (m s a t · b c i f · n o h d · g l e p · r u j k · w y v z x qu).
- Four card types: **new sound**, **find it** (child alone), **say it** (with a grown-up), **blend** (short decodable words).
- Spaced review after Word Castle's engine: boxes 0–5, intervals 1 / 3 / 7 / 21 days; a miss comes back sooner.
- **Heart words** (a, the, is) taught on their own cards, with the irregular part in gold.
- **Little books**: five short decodable stories, one opening with each letter group from group 2 on. The picture appears only after the child reads the page; tapping a word plays its sounds.
- **Starting point**: a three-minute parent check (letters known, a few words) so a child who already knows sounds starts in the right place.
- **Stage 3 patterns** (open once every letter sound is growing): *sh, ch, th, ck, wh, ng, nk*, then *l-*, *r-* and *s-* blends and end blends (*-nd, -mp, -st…*). One new pattern a day, about five minutes: hear it, find it, blend three words, read two little pages (picture after reading), and write two words on paper. Every word and page was checked to use only what has been taught so far. Pattern sounds can be recorded in your voice too.
- **Mixed-up sounds** view for parents: which letter a child tapped when they heard another.
- When a group reaches "growing" (remembered on a later day), it points to that group's printable mini-book.
- Grown-ups area (simple math gate): record each sound, see progress, settings, save/load a progress file to move between devices.
- No dependencies, no build step, no accounts, no tracking. Progress in `localStorage`, recordings in IndexedDB.
- Installable and offline when served from GitHub Pages or learningfolk.com.

Without recordings, the device voice says the picture word ("moon") instead of the pure sound, and "find it" becomes a beginning-sound game. Recording your own voice is strongly recommended.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
