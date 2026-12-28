# AI engineer trainer

A practice app for someone who can code and is new to AI. It has 24 short lessons, spaced review, eight projects, reading, books, podcasts, a list of recent changes, and drafts for LinkedIn posts.

## Open it

Open `index.html` in a browser. There is nothing to install or build. Progress stays in that browser; use **Settings and your data** to move it.

On the private claude.ai page, progress is saved to your account's private storage. Audio lessons, answer checking and "Check what's new" appear there when available, and use your Claude allowance.

## How review works

- A missed question returns the next day.
- A correct one returns after 3, 7, 16, then 35 days.
- A skill is strong when about 80% of its questions have been recalled at both 3 and 7 days. Finishing lessons, reading and listening don't count towards that.

## Change the content

| File | What it holds |
|---|---|
| `content.js` | Skills, lessons, questions, audio scripts, projects |
| `library.js` | Posts, books, podcasts, recent changes |
| `index.html` | Layout, styles and the app itself |

- In a question, the **first** option is the correct one. The app shuffles them.
- Keep the options similar in length, so length doesn't give the answer away.
- Don't reuse or rename an `id`: saved progress is stored against it.
- When you check the links, update `CHECKED` in `library.js`.
