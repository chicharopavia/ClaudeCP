# Member platform: plan for a beta by Friday 26 March 2027

A companion web app for members who finished the course and filled in its workbook. The workbook stays the
calculator. The app is its **clock, memory and mirror**: it reminds members of their own reviews, remembers
every decision until its 90-day review, and records whether they kept the rules they wrote themselves.

It is education, not advice. It never tells anyone what to buy, sell or hold.

> **This repository is public.** Keep the course workbook, member data, passwords and API keys out of it.
> Consider making it private before real code goes in (GitHub → Settings → General → Danger Zone →
> Change visibility). The `.gitignore` already blocks spreadsheets and secret files.

## The time cap

| Date | What happens |
|---|---|
| Tue 22 Dec – Sun 3 Jan | Preparation: about 4 hours, no code ([plan](docs/plan.md#preparation)) |
| Mon 4 Jan 2027 | Build week 1 starts |
| Sun 10, 17, 24, 31 Jan | Paper test of the weekly review with 5–8 graduates, no app needed |
| Sun 24 Jan | Tripwire: sign-in and one private form must work on a real web address |
| Mon 1 Feb | Decision: do people actually do the weekly review? Go, change, or stop |
| **Mon 1 Mar** | **Pilot: 5 members use the weekly loop** |
| **Fri 26 Mar** | **Beta invitations: 10–30 members** |
| Wed 31 Mar | Members' first quarterly review inside the app |
| Thu 24 Jun | 90-day review of the beta itself |

The dates are fixed. The scope is what moves: [the cut order](docs/plan.md#what-gets-cut-first) says what
goes first when a week slips, and [the never-cut list](docs/plan.md#what-is-never-cut) says what stays.

## Start here this week

1. Read [docs/product.md](docs/product.md) (10 minutes). It says what the beta is, what it is not, and
   where the original idea was changed and why.
2. Answer the [open questions](docs/plan.md#open-questions-only-you-can-answer). Four of them change the plan.
3. Message 5–8 graduates and ask them to join the four-Sunday paper test
   ([script and form](docs/beta-metrics.md#the-paper-test-before-and-during-the-first-build-weeks)).

## The documents

| File | What it answers |
|---|---|
| [docs/product.md](docs/product.md) | What are we building, for whom, and what is deliberately left out? |
| [docs/plan.md](docs/plan.md) | What do I do each week, how do I know a week is done, what gets cut? |
| [docs/build-guide.md](docs/build-guide.md) | Which tools, what do they cost, how is the data shaped, how do I work with an AI assistant as a beginner? |
| [docs/legal-and-privacy.md](docs/legal-and-privacy.md) | Where is the line between education and advice, and what must exist before members sign in? |
| [docs/beta-metrics.md](docs/beta-metrics.md) | How will I know whether the beta worked? |
| [CLAUDE.md](CLAUDE.md) | Standing rules for any AI coding session in this repository |

The screen designs (phone and desktop) live in a private design canvas, not in this repository.

## A note on the facts in these documents

Prices, free-tier limits, store rules and legal summaries were gathered from web search summaries on
21 December 2026. They were not confirmed on the vendors' or regulators' own pages. Before you pay for
anything or rely on a legal point, check the official page. Nothing here is legal advice.
