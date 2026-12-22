# The plan, week by week

Sized for a beginner working with an AI coding assistant, about **8–10 hours a week**. The whole build is
roughly 110 hours. If you have 5 hours a week, every date below moves out by about 80%; do not keep the
dates and work nights. Change the scope or the dates, on purpose, in this file.

Each week has one goal, what you will learn, and a "done when" you can check yourself by clicking through
the real thing. If a week is not done by Sunday, do not carry it silently into the next one: open
[the cut order](#what-gets-cut-first) and cut.

## Preparation

**Tue 22 Dec – Sun 3 Jan · about 4 hours · no code**

- [ ] Answer the [open questions](#open-questions-only-you-can-answer).
- [ ] Invite 5–8 graduates to the paper test (first Sunday is 10 Jan). Script in
      [beta-metrics.md](beta-metrics.md#the-paper-test-before-and-during-the-first-build-weeks).
- [ ] Book one hour with a lawyer who knows financial-services and privacy rules in your country, for
      some time in January. Bring the questions in [legal-and-privacy.md](legal-and-privacy.md#five-questions-for-the-lawyer).
- [ ] Make this repository private, or decide knowingly to keep it public.
- [ ] Create the accounts listed in [build-guide.md](build-guide.md#accounts-to-create). All free to start.
- [ ] Look through the design canvas once and write down what you would change. Do not start building it.

## Build weeks 1–4: foundations and the weekly review

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **1** · 4–10 Jan | A page you made is live on a real web address, and you can sign in to it | What a frontend, a backend, a database and "deploying" are. How to run the project on your computer. How to save your work with git | You open the address on your phone, sign in with your email, and see "Hello, *your name*" |
| **2** · 11–17 Jan | The rules list: a signed-in member sees their rules and can add one | Database tables. Row-level security: the setting that makes each member see only their own rows | **The two-account test passes**: sign in as a second test member and confirm you cannot see the first one's rules, in the app *and* by asking the database directly |
| **3** · 18–24 Jan | Weekly review, steps 1–2: state check and rule moments are saved | Forms, saving and loading, multi-step screens | You complete steps 1–2 on your phone, close the browser, reopen, and the entries are there |
| **4** · 25–31 Jan | Weekly review, steps 3–5, and Home shows what is due | Dates and time zones. Showing a list of things that are due | You do a full weekly review in under 4 minutes on your phone. Home changes after you close the week |

**Tripwire, Sun 24 Jan.** If sign-in plus one private, saved form is not working on a real web address by
tonight, stop coding. Switch to the no-code fallback in
[build-guide.md](build-guide.md#the-fallback-if-code-is-not-working-by-24-january) and keep the same dates.
This is not failure; it is the plan working.

**Decision, Mon 1 Feb.** Read the paper-test results against the bar in
[beta-metrics.md](beta-metrics.md#the-bar-for-go). Go, change the ritual, or stop.

## Build weeks 5–8: decisions, the weekly email, setup, and safety

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **5** · 1–7 Feb | The Checkpoint: log an impulse, a 48-hour clock starts; after it ends, the five anchors and the verdict; the decision log | Storing a moment in time and computing "has it ended?" on the server, not on the phone | You log an impulse, cannot reach "Proceed" before the clock ends (change the test clock to 2 minutes to check), and the decision shows in the log |
| **6** · 8–14 Feb | One weekly email on the member's chosen day; decisions come back for a process score after 90 days | Scheduled jobs. Sending email from your own domain so it is not marked as spam | The email arrives in two different mail providers on the right day, with a link that opens the review. A test decision dated 90 days ago appears as "due" |
| **7** · 15–21 Feb | First-run setup ("bring your workbook"), the terms and privacy pages, the consent screen, **export my data** and **delete my account** | Why consent is recorded with a date and a version. What deleting really means in a database | A brand-new test member can go from invitation email to a finished first weekly review without your help. Export downloads a file. Delete removes every row (check in the database) |
| **8** · 22–28 Feb | Hardening: the paid database plan with backups, the security checker clean, the two-account test for **every** table, error logging, install-to-home-screen on phones | How to restore a backup. How to read an error log | You restore yesterday's backup into a test project. A friend installs the app on an iPhone and an Android phone and completes a review |

**Pilot gate, Mon 1 Mar.** Invite 5 members (ideally from the paper test) to the weekly loop only: Home,
weekly review, Checkpoint, decision log, rules list. Go only if every box in
[the never-cut list](#what-is-never-cut) is ticked. If not, the pilot moves a week; the beta date does not,
and something from weeks 9–11 is cut instead.

## Build weeks 9–12: the money screens, the briefing, and the beta

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **9** · 1–7 Mar | Monthly review: net worth log (table and one line chart), the six typed numbers, the two monthly rules. Fix what the pilot's first week showed | Simple charts. Reading what real users do instead of guessing | You complete a monthly review as a test member. You have talked to at least 2 pilot members |
| **10** · 8–14 Mar | Portfolio: allocation targets, holdings as typed amounts with an "as of" date, drift, "Inside" / "Past the trigger"; amounts editable only inside the quarterly review | Calculations on the server; rounding; read-only states | The numbers match the workbook's portfolio tab for your own test data, to the decimal |
| **11** · 15–21 Mar | Rule amendments with the 48-hour wait; the doctrine as a read-only page; the monthly briefing (you enter the five items in the database dashboard; no admin screen yet) | Versioning: keeping the old row instead of overwriting it | A proposed amendment cannot take effect early. The briefing shows five items and ends |
| **12** · 22–26 Mar | Fix pilot findings. Final checks. Write the invitation | Saying no to new ideas in the last week | Every box in the never-cut list is ticked again. **Invitations go out Fri 26 Mar** |

Members' first quarterly review inside the app is **Wed 31 Mar**, five days after they join. That is the
reason the portfolio screens land in week 10 and not later.

## What gets cut first

When a week slips, cut in this order. Each cut has a cheaper stand-in so members lose little.

1. **The briefing page** → send the five headlines as a plain monthly email you write by hand.
2. **The 48-hour wait on amendments** → rules can be edited, but a reason is required and the old version
   is kept and shown.
3. **The lock on holdings between quarterly reviews** → amounts are editable any time, each with its
   "as of" date.
4. **The net worth chart** → the table alone.
5. **The desktop-specific layouts** → the phone layout, centred, on a desktop screen.
6. **The doctrine page** → members keep reading it in the workbook; the weekly review still quotes one row.

## What is never cut

- [ ] Sign-in works, and **every** table passes the two-account test.
- [ ] The education-not-advice statement, the terms, the privacy notice, and recorded consent.
- [ ] Export my data, and delete my account.
- [ ] Backups are on, and you have restored one once.
- [ ] The weekly review, the Checkpoint clock, and the weekly email.
- [ ] No screen tells a member what to buy, sell or hold, and none shows gains or losses.

## After the beta opens

- **Weeks 1–6 of the beta:** change nothing but bugs. Watch the six numbers in
  [beta-metrics.md](beta-metrics.md#the-beta-scorecard). Talk to five members.
- **Thu 24 Jun:** the 90-day review. Score the process first (did you follow this plan?), then the outcome.
- **Only then** decide about app stores, a spreadsheet import, an admin screen for the briefing, or charging.

## Open questions only you can answer

The first four change the plan. Answer them before 4 January.

1. **Whose programme is this?** If you are not the owner of the course and its workbook, get written
   permission before building on them. If you are, say so in the terms.
2. **Which country are you in, and where do your members live?** This decides which privacy law applies,
   what consent must look like, and what the lawyer needs to check.
3. **How many hours a week do you really have?** The dates assume 8–10.
4. **Is the beta free for members?** Free is simpler (no payments, fewer consumer-law duties). Charge after
   the 90-day review if the scorecard says it is worth paying for.
5. Which language do members read, and is the workbook's currency (US dollars) right for all of them?
6. Do you own a domain name to send email from? If not, buying one is a week-6 task (about 12 USD a year).
7. Do you have a Mac? Only matters later, for an iPhone app-store version.
