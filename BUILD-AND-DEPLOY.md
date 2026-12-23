# littlemonkeydance.com — Build & Deploy Notes

This file documents how the public website is built and deployed, for whoever maintains it next. The site itself is the public face of littlemonkeydance LLC (calm learning apps for autistic children).

## What the site is

- **Plain static HTML** — 8 hand-maintained pages, no build step, no framework, no JavaScript pipeline: `index.html`, `about.html`, `monkey-maze.html`, `hear-it-tap-it.html`, `visual-story-learning.html`, `parents.html`, `support.html`, `privacy.html`.
- Key assets at repo root / `images/`: **`mascot.webp`** — the canonical brand mascot (monkey-with-book mark; this file is the primary character reference for ALL brand production, including the movie intro — see the Movie Intro knowledge base), the app icon/screenshot images per page.
- Also in repo: `CNAME` (custom domain), `robots.txt`, `sitemap.xml`, `llms.txt`.

## Hosting & deploy

- **GitHub Pages**, served from this repo's `main` branch, custom domain **littlemonkeydance.com** (via the `CNAME` file).
- **Deploy = push to `main`.** There is no staging branch and no CI. After pushing, verify: every page returns HTTP 200, and any swapped image's live bytes match the intended file (hash-compare the served file — this check caught mistakes before and is part of the routine).
- Content state (December 2026): three app cards (Monkey Maze "In testing", Visual Story Learning "Coming January 2027", Hear It, Tap It "In testing for iPad and iPhone"); the suite teased as "More learning, on the way" (no dates); the founder's story in her own first-person voice; the Privacy page dated December 22, 2026 (includes the one-sentence disclosure of the listening app's private-iCloud backup).

## Content rules (binding)

- **The founder's voice is first-person and lived-experience** — real moments first; never résumé-like copy about her, never generic marketing voice.
- **No clinical or outcome claims** about the apps — parent-observed, practice language only (e.g., the Maze page's benefits list is phrased as what families observe, not what the app clinically does).
- A bonding / parent-child together-time thread runs site-wide (the owner's direction).
- The Support page points to the domain support mailbox published on that page. Domain email is hosted on **Zoho Mail** (the domain's public MX records show the provider): the published support/hello addresses are aliases that route to a monitored mailbox (the apps carry the support address as their support contact). No credentials or account details are recorded here.

## Screenshot freshness

- App screenshots on the site come from the CURRENT TestFlight build's QA captures, per app. When a build changes what a page shows (e.g., Monkey Maze build 6's garden captures; build 7's wavy path will change them again), swap the images, rewrite the alt text/captions to match what the new image actually shows, hash-verify the live files, and confirm the old shots are gone.

## Restyle rule (learned the hard way)

- A paper-cut restyle of the whole site was built and **reverted** in December 2026: it re-skinned CSS without creating any artwork in the new style, and read as if the images had been removed. **Any future restyle FIRST creates the artwork (mascot illustration + one illustration per game) in the target style for the owner's approval as images, THEN rebuilds the site around the approved art.** No CSS-only re-skins.
