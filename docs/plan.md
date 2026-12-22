# The plan, week by week

Sized for a beginner working with an AI coding assistant.

**The hours, honestly.** The coding is roughly 100 hours. You have 11 weeks and 5 days of build time: about
94 hours at 8 a week, 117 at 10. Work that is not coding (the paper test, the lawyer, writing the terms and
the privacy notice, talking to pilot members, writing the briefing) adds roughly 20–30 hours. So plan
**10–12 hours a week in total**. If you have 8, you are about 30 hours short: take the first two cuts from
[the cut order](#what-gets-cut-first) today. If you have 5, the same work takes 24 to 26 weeks and the beta
moves to late June or early July 2027: write that date into this file. Do not keep these dates and work
nights.

Each week has one goal, what you will learn, and a "done when" you can check yourself by clicking through
the real thing. If a week is not done by Sunday, do not carry it silently into the next one: open
[the cut order](#what-gets-cut-first) and cut.

## Preparation

**Tue 22 Dec – Sun 3 Jan · about 10 hours · no code.** Do it in this order; the first three have other
people's calendars in them.

- [ ] Answer the [open questions](#open-questions-only-you-can-answer). *(30 minutes)*
- [ ] **Paper test.** Invite 5–8 graduates (the first Sunday is 10 Jan) and build the seven-question form.
      Script, form rules and the bar in
      [beta-metrics.md](beta-metrics.md#the-paper-test-before-and-during-the-first-build-weeks). *(2 hours)*
- [ ] **Lawyer.** Book a first meeting for the week of 4 or 11 Jan with someone who knows financial-services
      and privacy rules where you and your members live, and agree a fixed fee for a written review in
      February. Bring the [questions](legal-and-privacy.md#questions-for-the-lawyer). *(1 hour)*
- [ ] **Make this repository private** before the first line of app code, by Sun 3 Jan. *(10 minutes)*
- [ ] **Domain and email.** Buy the domain name, create the email-service account and connect the domain to
      it. The connection can take a day or two to be confirmed, and week 1 needs it. *(1.5 hours)*
- [ ] **Accounts and tools.** Create the accounts in [build-guide.md](build-guide.md#accounts-to-create) and
      install what [your computer needs](build-guide.md#on-your-computer-before-week-1). *(2 hours)*
- [ ] **Try the fallback for two hours**, so that Tripwire 1 is a real option and not a hope. What the test
      must show is in [build-guide.md](build-guide.md#the-fallback-if-code-is-not-working-by-24-january). *(2 hours)*
- [ ] Look through the design canvas once and write down what you would change. Do not start building it.
      *(30 minutes)*

The lawyer booking and the fallback test may run into the week of 4 Jan. Nothing else may.

## Build weeks 1–4: foundations and the weekly review

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **1** · 4–10 Jan | A page you made is live on a real web address, and you can sign in to it with a six-digit code sent by email. Public sign-up is off; you add your two test addresses by hand | What a frontend, a backend, a database and "deploying" are. How to run the project on your computer. How to save your work with git | You open the address on your phone, type your email, type the code you receive, and see "Hello, *your name*". You do the same from the app's icon on a real iPhone's Home Screen and stay signed in |
| **2** · 11–17 Jan | The rules list: a signed-in member sees their rules and can add one | Database tables. The two settings that keep each member's rows private: who may use a table at all (a grant) and which rows they may touch (row-level security) | **The two-account test passes, as a script**: member B cannot read, add, change or delete member A's rules, and a signed-out visitor gets nothing. Paste the output into `docs/log.md` |
| **3** · 18–24 Jan | Weekly review, steps 1–2: the state check and the rule moments are saved | Forms, saving and loading, multi-step screens | You complete steps 1–2 on your phone, close the browser, reopen, and the entries are there |
| **4** · 25–31 Jan | The rest of the weekly review without the Checkpoint: step 3 offers only "decisions made without the Checkpoint", step 4 says "Nothing to score yet", step 5 closes the week. Home shows what is due | Dates and time zones. Showing a list of things that are due | You do a full weekly review on your phone in about 3 minutes; the bar is under 4. Home changes after you close the week |

**Tripwire 1, Sun 24 Jan.** By tonight, on a real web address: sign-in works, one private form saves and
loads, the two-account test passes, and week 3 is done or a cut has been taken. If not, stop coding and
switch to the no-code fallback in
[build-guide.md](build-guide.md#the-fallback-if-code-is-not-working-by-24-january), keeping the same dates.
This is not failure; it is the plan working.

**Decision on the paper test, Fri 5 Feb.** The form closes Wed 3 Feb and the calls happen Mon 1 – Thu 4 Feb.
Read the results against the bar in [beta-metrics.md](beta-metrics.md#the-bar-for-go): go, change the
ritual, or stop. If it is "change the ritual", two more Sundays follow and the second reading, on
Tue 16 Feb, is go or stop only. Week 5 starts on Mon 1 Feb whatever the result, because the Checkpoint is
needed either way.

## Build weeks 5–8: decisions, the weekly email, setup, and safety

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **5** · 1–7 Feb | The Checkpoint: log an impulse and a 48-hour clock starts; when it has ended, step 3 of the weekly review asks what happened; the five anchors with "See the verdict"; the decision log | Storing a moment in time and letting the database, not the phone, decide whether it has ended | You log an impulse. With your phone's clock set two days ahead, the anchors stay closed. In the test project, where the wait is set to 2 minutes in one named place, the decision appears in step 3 once the wait ends. A Wait cannot be turned into Proceed on the same screen. The decision shows in the log |
| **6** · 8–14 Feb | One weekly email on the member's weekly day (set by hand for your test members until setup step 6 exists in week 7), with an off switch on a first, one-line version of "Account and your data" | Scheduled jobs. Why the email goes out from your own domain | The email arrives in two different mail providers on the right day and says how to switch it off, with your name and a way to reach you. Its link opens the app; a signed-out member is asked for a code and lands on the review. With the switch off, nothing is sent |
| **7** · 15–21 Feb | Invitations and first-run setup: only invited addresses get in; setup steps 1–4 and 6 (ground rules and consent, rules, guardrails, Doctrine with its own agreement, rhythm); the weekly review's closing step quotes one Doctrine row for members who stored one; the terms and privacy pages; "Account and your data" with **export** and **delete** | Why consent is recorded with a date and a version. What deleting really means in a database | A new invited test member goes from the invitation email to a finished first weekly review without your help, using a short test workbook. An address you did not invite cannot get in. Export downloads a file. Delete removes every row and the sign-in record (check in the database) |
| **8** · 22–28 Feb | The live project and hardening: create `prod` in its own organisation on the paid plan, apply the saved database changes with one command, practise a backup restore onto `prod` while it holds only test accounts, the security checker clean, the two-account script for **every** table, error logging, the limit on sign-in emails raised, installing to the Home Screen | How to restore a backup. How to read an error log. Why test and live are kept apart | The restore worked and the test accounts are still there. The two-account script passes against `prod`; its output is in `docs/log.md`. A friend installs the app on an iPhone and an Android phone and completes a review |

**Tripwire 2, Sun 14 Feb.** By tonight: the 48-hour clock is decided by the database (the phone-clock test
of week 5 passes) and the scheduled weekly email, sent from your own domain, has reached two mail providers.
If not, write a new beta date into this file or take cuts, today.

**The lawyer's written review.** Write the terms, the privacy notice and the consent wording away from the
keyboard in weeks 3–5. Send them on **Mon 15 Feb**; the answer is due **Fri 26 Feb**. No written answer, no
pilot: the pilot moves, not the review.

**Pilot gate, Mon 1 Mar.** Invite 5 members (ideally from the paper test) to the weekly loop only: Home,
weekly review, Checkpoint, decision log, rules list. Go only if every box is ticked in
[the never-cut list](#what-is-never-cut) and in the legal file's list of
[what must exist before the pilot](legal-and-privacy.md#what-must-exist-before-the-pilot-1-march). Two boxes
on that second list are writing, not code, and belong to week 8: the one-page incident plan, and the list
of suppliers with their data-processing agreements accepted. If a box is open, the pilot moves a week; the
beta date does not, and something from weeks 9–11 is cut instead.

## Build weeks 9–12: the money screens, the briefing, and the beta

| Week | Goal | You will learn | Done when |
|---|---|---|---|
| **9** · 1–7 Mar | Monthly review: the net worth log (table and one line chart), the six numbers (two carried over from the log, four typed from the workbook), the rules the member linked to monthly numbers, closing the month. Fix what the pilot's first week showed | Simple charts. Reading what real users do instead of guessing | You complete a monthly review as a test member. You have talked to at least 2 pilot members |
| **10** · 8–14 Mar | Portfolio: setup step 5 (allocation targets, the drift trigger, and holdings as typed amounts with their date), drift, "Inside" / "Past the trigger", a correction with a written reason. Pilot members finished setup before step 5 existed: the Portfolio screen offers it to them until it is done. The quarterly review is the same form, reopened on the member's own date | Calculations in the database; rounding; read-only states | The numbers match the workbook's portfolio tab for your own test data, to the decimal |
| **11** · 15–21 Mar | Rule amendments with the 48-hour wait; the Doctrine as a read-only page; the monthly briefing (you enter the five items in the database dashboard, members choose their fields on the Briefing page, an issue opens when the member closes the month) | Versioning: keeping the old row instead of overwriting it | A proposed amendment cannot take effect early, and proposing again restarts the wait. The briefing shows five items and ends |
| **12** · 22–26 Mar | Fix pilot findings. Final checks. Write the invitation | Saying no to new ideas in the last week | Every box in the never-cut list is ticked again. **Invitations go out Fri 26 Mar**, to invited addresses only, in two batches if the limit on sign-in emails is still low |

**The quarterly rhythm is not tested in this beta.** Holdings are typed for the first time in setup, with
their date. A member who typed their holdings in setup less than 30 days before their quarterly date is not
asked again until the next one; for members whose date is the quarter-end, that is **Wed 30 Jun 2027**,
after the beta's 90-day review. Say so in that review.

## Already cut, on purpose

Two things are out of the build before it starts. Both were chosen now so that no week has to find the
time later.

- **The return of a decision after 90 days for a process score.** Nobody has a 90-day-old decision before
  **Sun 30 May** (90 days after the pilot starts). It is built in April and released by **Fri 21 May**.
  Until then, step 4 of the weekly review says "Nothing to score yet".
- **Desktop-specific layouts.** The beta is one layout, designed for a phone, that also works in a desktop
  browser. The three screens drawn only for desktop (monthly review, Doctrine, first run) are built as one
  column.

## What gets cut first

When a week slips, cut in this order. Each cut has a cheaper stand-in so members lose little.

1. **The briefing page** → send the five headlines as a plain monthly email you write by hand.
2. **The 48-hour wait on amendments** → rules can be edited, but a reason is required and the old version
   is kept and shown.
3. **The net worth chart** → the table alone.
4. **The help screen for installing to the Home Screen** → one paragraph in the welcome email.
5. **The Doctrine page** → members keep reading it in the workbook; the weekly review still quotes one row.

## What is never cut

- [ ] Sign-in works, for invited addresses only, and **every** table passes the two-account script.
- [ ] The education-not-advice statement, the terms, the privacy notice, and recorded consent.
- [ ] Export my data, and delete my account.
- [ ] Backups are on, and you have restored one once.
- [ ] The weekly review, the Checkpoint clock decided by the database, and the weekly email with its off switch.
- [ ] No screen tells a member what to buy, sell or hold, and none shows gains or losses.
- [ ] No screen and no saved query lets you read one member's entries. You look at counts only.

## Screens that are not drawn yet

The canvas shows 21 screens (13 for the phone, 8 for the desktop) and the two navigation bars they share.
These are missing; each is plain, and each has a drawn relative to borrow from.

| Screen | Built in | Borrow from |
|---|---|---|
| Sign-in: email, then the six-digit code | week 1 | any drawn form field and primary button |
| Add a rule | week 2 | the IF and THEN fields of the amendment screen |
| Weekly review step 4 with nothing to score | week 4 | the drawn step 4 without the decision and the score buttons, with the line "Nothing to score yet" |
| The weekly email | week 6 | three lines of plain text, no layout |
| "Account and your data": the email switch first, then export, delete and the consent date | weeks 6–7 | plain rows with one button each, like the rules list |
| Setup steps 2–4 and 6, the terms and privacy pages | week 7 | the first-run screen and the rules list |
| Invitation and welcome emails | weeks 7–8 | plain text |
| The help screen for installing to the Home Screen | week 8 | plain text, the same steps as the welcome email |
| The monthly review on a phone | week 9 | the desktop drawing, as one column |
| Setup step 5 and the quarterly form | week 10 | the Portfolio rows, as fields |
| Choosing briefing fields on the Briefing page (you write the list of fields first) | week 11 | the "Fields you chose" block of the desktop Briefing, as tick boxes |
| The Doctrine on a phone | week 11 | the desktop drawing, as one column |

Ask the assistant for the plain version first and compare it with the drawn screens. Do not draw new
screens while you are building; that is a second project.

## After the beta opens

- **April:** build the one thing that was cut on purpose, the 90-day process score, and release it by
  **Fri 21 May**. Write the six count-only queries for the
  [scorecard](beta-metrics.md#the-beta-scorecard). Apart from that, change nothing but bugs for the first
  six weeks, and talk to five members.
- **Thu 24 Jun:** the 90-day review. Score the process first (did you follow this plan?), then the outcome.
- **Only then** decide about app stores, separate desktop layouts, a spreadsheet import, an admin screen for
  the briefing, or charging. New ideas before then go into [ideas.md](ideas.md).

## Open questions only you can answer

The first four change the plan. Answer them before 4 January.

1. **Whose programme is this?** If you are not the owner of the course and its workbook, get written
   permission before building on them. If you are, say so in the terms.
2. **Which country are you in, and where do your members live?** This decides which privacy law applies,
   what consent must look like, where the database may sit, and what the lawyer needs to check.
3. **How many hours a week do you really have?** The dates assume 10–12 in total.
4. **Is the beta free for members?** Free is simpler (no payments, fewer consumer-law duties). Charge after
   the 90-day review if the scorecard says it is worth paying for.
5. Which language do members read, and is the workbook's currency (US dollars) right for all of them?
6. Do you own a domain name to send email from? If not, buy one this fortnight (about 12 USD a year; check
   the current price).
7. Do you have a Mac? Only matters later, for an iPhone app-store version.
