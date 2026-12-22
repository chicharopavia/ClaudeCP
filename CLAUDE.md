# Standing rules for AI coding sessions in this repository

The owner is new to coding. Explain before you build, build in small slices the owner can click through,
and end every session by saying what works, what does not, and what to test.

Read `docs/plan.md` for the current week's goal and `docs/product.md` for what the product is and is not.
Do not add features that are not in the plan; put ideas in `docs/ideas.md` instead.

## The product in two lines

A companion web app to a course workbook. It records a member's own rules and decisions, keeps their review
calendar, and shows them whether they followed their own rules. It is education, never advice.

## Rules that are never broken

1. **Privacy first.** Every table that holds member data has a `user_id` column, a grant for signed-in
   members only, row-level security turned on, and a policy that limits rows to their owner. Nothing is
   ever granted to anonymous visitors. When you add or change a table, list its grants and policies, add
   it to the two-account script, and run the script with the owner: member B cannot read, add, change or
   delete member A's rows, and a signed-out visitor gets nothing.
2. **No secrets in the repository or the frontend.** Only the publishable key is used in the browser.
3. **No advice.** No code or copy may tell a member what to buy, sell, hold or rebalance, suggest a target
   or a threshold, or use "recommended", "for you" or "people like you". The app records, calculates from
   the member's own numbers, and flags against thresholds the member set, in neutral words. The briefing
   is never filtered or ordered using a member's allocation, holdings or decisions.
4. **No investment gains or losses, returns, prices, price quotes, red/green performance colours,
   streaks, points, badges or push notifications.**
5. **The weekly review and Home show no money figures.** Money appears only in the monthly review and the
   portfolio screens, always with the date it is "as of". A member's own words may contain an amount; the
   app never adds one anywhere else.
6. **Collect less.** No account numbers, bank or broker connections, identity documents or file uploads.
   No record of how often a member opens the app.
7. **Keep history.** A changed rule or a corrected amount adds a new row; it never overwrites the old one.
8. **Time is decided on the server.** Whether a 48-hour clock has ended is computed in the database, and
   time columns are written only by the database. The waits are 48 hours and 90 days in `prod`; short test
   times exist only in `dev`, set in one named place.
9. **No AI features that read a member's portfolio, decisions, rule moments or doctrine.**
10. **Never commit** the course workbook, spreadsheets, exports, design files, or any real member data.
    Never write the course's name, the owner's name, or sentences copied from the workbook into this
    repository. The built app reads the course's name and the workbook's sentences from settings that
    live outside the repository; in code, leave a named gap for each.
11. **No owner view of a member.** No screen, script or saved query shows one member's entries. The owner
    sees counts only.
12. **Work only in the `dev` project.** Never ask for, store or use any `prod` key or password, and never
    read `prod` rows. Changes reach `prod` only through a command the owner runs.
13. **Invited addresses only.** Public sign-up stays off.

## Working style

- One goal per session, taken from the plan. Say how the owner will test it before writing code.
- Prefer the simplest thing that works: plain forms, plain lists, one chart at most.
- One layout, designed for a phone, that also works in a desktop browser. No separate desktop layouts in
  the beta.
- Use the versions the project already pins. Do not upgrade dependencies unless something is broken.
- When a week's goal cannot be finished, say so and point to the cut order in `docs/plan.md`.
- At the end of a session: commit, push, and remind the owner to write three lines in `docs/log.md`.
