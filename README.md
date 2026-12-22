# In-Person Skills Environment

Shell only. Site: https://damonigraham427-ship-it.github.io/in-person-skills-environment/

Pamphlet site in the same style as the exams site (`exams.html`): bubble pages, a scrollable page-selection bar, per-tab reorder controls, device-saved order in localStorage, and a Reset order control.

Pages, in default order: Page 7, Page 8 (with inner pages Chapter 11 — Airway Management and Discord Practice Exams), Page 9, Test Block 1, Test Block 2, Test Block 3, Leaderboard.

- `index.html` — the pamphlet shell. Page 7, 8 and 9 are empty environment containers for now; content arrives in a later step. No Page 7/8/9/10 content has been copied, and there is no portal door yet.
- `style.css` — pamphlet styling adapted from the exams site.
- `pamphlet.js` — page switching, reorder (localStorage key `in-person-skills-page-order`), Reset order, and the inner-page scroll for Pages 8 and 9.
- `exam-takes.js` — renders "Taken X time(s)" after quiz links from the shared `exam-takes` localStorage counters; scans on load and on later content changes.
- `test-block.js` — Test Block move system with three blocks. Every expandable tab gets Send to Test Block 1/2/3; tabs on a Test Block page get Send back to their exact original spot. Moves persist in the existing `exams-test-block-v1` key, with entries lacking a block mapping to Test Block 1.
- `leaderboard.js` — top 50 tests by `exam-takes` counters, only tests taken at least once, refreshed every time the Leaderboard page is shown. Titles are fetched live from the exams quiz bank page (`https://damonigraham427-ship-it.github.io/exams/discord-chapter-quiz.html`), parsing its `#question-bank` JSON; a small built-in lookup in the file is only a fallback.
