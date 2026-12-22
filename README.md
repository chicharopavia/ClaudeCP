# Member platform: plan for a beta by Friday 26 March 2027

A companion web app for members who finished the course and filled in its workbook. The workbook stays the
calculator. The app is its **clock, memory and mirror**: it reminds members of their own reviews, remembers
every decision until its 90-day review, and records whether they kept the rules they wrote themselves.

It is education, not advice. It never tells anyone what to buy, sell or hold.

> **This repository is public. Make it private before the first line of app code, by Sun 3 Jan**
> (GitHub → Settings → General → Danger Zone → Change visibility). Either way, keep the course workbook,
> member data, passwords and API keys out of it. The `.gitignore` already blocks spreadsheets, exports,
> design files and secret files.

## The time cap

| Date | What happens |
|---|---|
| Tue 22 Dec – Sun 3 Jan | Preparation: about 10 hours, no code ([plan](docs/plan.md#preparation)) |
| Mon 4 Jan 2027 | Build week 1 starts |
| Sun 10, 17, 24, 31 Jan | Paper test of the weekly review with 5–8 graduates, no app needed |
| Sun 24 Jan | Tripwire 1: sign-in, one private form and the two-account test work on a real web address, or you switch to the fallback |
| Fri 5 Feb | Decision: do people actually do the weekly review? Go, change, or stop |
| Sun 14 Feb | Tripwire 2: the 48-hour clock is decided by the database, and the scheduled weekly email arrives from your own domain |
| Fri 26 Feb | The lawyer's written answer on the terms, the privacy notice and the consent wording is due |
| **Mon 1 Mar** | **Pilot: 5 members use the weekly loop** |
| **Fri 26 Mar** | **Beta invitations: 10–30 members, invited addresses only** |
| Fri 21 May | The 90-day process score, cut from the first build on purpose, is released |
| Thu 24 Jun | 90-day review of the beta itself |

The dates hold at 10–12 hours a week in total. When a week slips, the scope moves first:
[the cut order](docs/plan.md#what-gets-cut-first) says what goes, and
[the never-cut list](docs/plan.md#what-is-never-cut) says what stays. Two things are
[already cut](docs/plan.md#already-cut-on-purpose).

## Start here this week

1. Read [docs/product.md](docs/product.md) (15 minutes). It says what the beta is, what it is not, and
   where the original idea was changed and why.
2. Answer the [open questions](docs/plan.md#open-questions-only-you-can-answer). Four of them change the plan.
3. Message 5–8 graduates and ask them to join the four-Sunday paper test, and build its form
   ([script and form](docs/beta-metrics.md#the-paper-test-before-and-during-the-first-build-weeks)).
4. Book the lawyer's first meeting for the week of 4 or 11 Jan
   ([questions](docs/legal-and-privacy.md#questions-for-the-lawyer)).
5. Make this repository private.

The rest of the fortnight is in [the preparation list](docs/plan.md#preparation).

## The documents

| File | What it answers |
|---|---|
| [docs/product.md](docs/product.md) | What are we building, for whom, what is deliberately left out, and which rules does the app follow? |
| [docs/plan.md](docs/plan.md) | What do I do each week, how do I know a week is done, what gets cut? |
| [docs/build-guide.md](docs/build-guide.md) | Which tools, what do they cost, how is the data shaped, how do I work with an AI assistant as a beginner? |
| [docs/legal-and-privacy.md](docs/legal-and-privacy.md) | Where is the line between education and advice, and what must exist before members sign in? |
| [docs/beta-metrics.md](docs/beta-metrics.md) | How will I know whether the beta worked? |
| [docs/ideas.md](docs/ideas.md) | Where do ideas go that are not in the plan? |
| [docs/log.md](docs/log.md) | What happened each session, in three lines? |
| [CLAUDE.md](CLAUDE.md) | Standing rules for any AI coding session in this repository |

The screen designs (phone and desktop) live in a private design canvas, not in this repository.
[How to read it](docs/product.md#how-to-read-the-design-canvas).

## A note on the facts in these documents

The facts were gathered on 21 and 22 December 2026 and checked in two passes. What the database service and
Apple say about their own products was read in their own documentation. The legal summaries, the research
findings and the other vendors' prices and limits rest on web search summaries and were not confirmed on
the official pages. Before you pay for anything or rely on a legal point, check the official page. Nothing
here is legal advice.
