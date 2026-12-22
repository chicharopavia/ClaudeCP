# Standing rules for AI coding sessions in this repository

The owner is new to coding. Explain before you build, build in small slices the owner can click through,
and end every session by saying what works, what does not, and what to test.

Read `docs/plan.md` for the current week's goal and `docs/product.md` for what the product is and is not.
Do not add features that are not in the plan; put ideas in `docs/ideas.md` instead.

## The product in two lines

A companion web app to a course workbook. It records a member's own rules and decisions, keeps their review
calendar, and shows them whether they followed their own rules. It is education, never advice.

## Rules that are never broken

1. **Privacy first.** Every table that holds member data has a `user_id` column, row-level security turned
   on, and a policy that limits rows to their owner. When you add or change a table, list its policies and
   walk the owner through the two-account test (member B cannot read or change member A's rows).
2. **No secrets in the repository or the frontend.** Only the publishable key is used in the browser.
3. **No advice.** No code or copy may tell a member what to buy, sell, hold or rebalance, suggest a target
   or a threshold, or use "recommended", "for you" or "people like you". The app records, calculates from
   the member's own numbers, and flags against thresholds the member set, in neutral words.
4. **No gains, losses, prices, tickers' quotes, red/green performance colours, streaks, points, badges or
   push notifications.**
5. **The weekly review and Home show no money figures.** Money appears only in the monthly review and the
   portfolio screens, always with the date it is "as of".
6. **Collect less.** No account numbers, bank or broker connections, identity documents or file uploads.
7. **Keep history.** A changed rule or a corrected amount adds a new row; it never overwrites the old one.
8. **Time is decided on the server.** Whether a 48-hour clock has ended is computed in the database.
9. **No AI features that read a member's portfolio, decisions or journal.**
10. **Never commit** the course workbook, spreadsheets, exports, or any real member data.

## Working style

- One goal per session, taken from the plan. Say how the owner will test it before writing code.
- Prefer the simplest thing that works: plain forms, plain lists, one chart at most.
- Use the versions the project already pins. Do not upgrade dependencies unless something is broken.
- When a week's goal cannot be finished, say so and point to the cut order in `docs/plan.md`.
- At the end of a session: commit, push, and remind the owner to write three lines in `docs/log.md`.
