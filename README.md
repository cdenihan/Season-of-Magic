# Season of Magic 4.0

A standalone animated holiday countdown for the 2026–2027 season. Open `index.html` in a browser; no dependencies, installation, accounts, or network requests are required.

## Behavior
- A new page visit plays only the most recent reached holiday milestone, even if it happened days ago. Before the first milestone, no celebration plays. Reloading replays the latest one; during continuous use, only newer events trigger. Returning from a sleeping tab catches up to the newest event.
- Christmas Eve, Christmas Day, and New Year's Day begin at midnight on the visitor's local calendar. Hanukkah nights December 4–11 use 4:45 PM local time, and the conclusion December 12 uses 5:30 PM local time. These are illustrative celebration times, not actual local sunset, nightfall, or religious lighting times. No location permission is required.
- The Hanukkah countdown advances to each subsequent night and switches to New Year's when the festival concludes. The Christmas countdown remains independent.
- Click journey milestones to explore dates, countdowns and Hanukkah nights. Celebrations play automatically, not on demand. Escape dismisses the overlay. Reduced motion is respected.
- This edition remains on the final New Year's milestone after January 1, 2027; it does not automatically calculate future holiday seasons.

## GitHub Pages
1. Create a public repository named `season-of-magic` on GitHub (or choose another name).
2. Upload `index.html`, `.nojekyll`, and optionally `README.md` to the root of the `main` branch.
3. In Settings > Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.
4. GitHub will display the published website URL once deployment completes.

## Verification
Before removing manual previews, 108 grouped Chromium browser checks passed, including 8 late openings, 7 repeat visits (fresh documents), 12 exact transitions, 12 previews and keyboard checks, 66 time-zone cases across 11 additional zones, interactive journey, mobile/reduced-motion/sleep/controls, and fireworks rendering/automatic dismissal. New York was also used for the full transition and late-opening suite. No uncaught JavaScript errors were observed. JavaScript syntax also passed `node --check`.

After removing manual previews, 21 simulated page openings across New York, Tokyo and Auckland plus a live Hanukkah transition and dismissal passed in Chromium. The journey and night picker remained interactive, preview controls were absent, and no uncaught JavaScript errors were observed. JavaScript syntax passed `node --check`.

Browser tests loaded the HTML into blank documents because network and file navigation are restricted in the test environment. Safari and deployed GitHub Pages were not independently tested. GitHub's connected tools do not expose repository creation or Pages configuration, so this package has not been published.
