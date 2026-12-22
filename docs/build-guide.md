# Build guide for a first-time builder

> Prices and limits below come from web search summaries on 21 December 2026 and were not confirmed on the
> vendors' own pages. Check the official pricing page before you rely on a number or pay for anything.

## The four pieces, in plain words

| Piece | What it is | What we use | Why this one |
|---|---|---|---|
| **Frontend** | The screens members see and tap | One web app built with React and TypeScript (project created with Vite), styled with Tailwind and the shadcn/ui components | The most common setup there is, so an AI assistant writes it well and every error message has been seen before |
| **Backend and database** | Where the data lives and who is allowed to see it | Supabase: a hosted Postgres database with sign-in built in | Sign-in, the database, the privacy rules and scheduled jobs in one place, with one dashboard to learn |
| **Hosting** | The computer that serves the app at a web address | A static host with a free tier that allows commercial use (Netlify or Cloudflare Pages) | The app is just files; nothing to maintain. Avoid free tiers that forbid commercial use |
| **Email** | The weekly reminder and the sign-in emails | An email service connected to your own domain (for example Resend) | The database's built-in email is for testing only: it is rate-limited and delivers only to your own team |

There is **one** app. On a phone it is the same web app, laid out for a small screen, and it can be added
to the home screen like an app (see [the phone path](#the-phone-path)). There is no separate mobile codebase
in the beta.

Use whatever versions today's project templates give you, write them down once (your assistant will "pin"
them), and do not upgrade anything during the 12 weeks unless something is broken.

## Accounts to create

All free to start. Use one dedicated email address for the project, turn on two-factor sign-in on each, and
keep the passwords in a password manager.

1. GitHub (you have it; this repository).
2. Supabase: create **two** projects, one called `dev` for testing and one called `prod` for real members.
   Choose the region closest to your members; it cannot be changed later.
3. Netlify or Cloudflare (hosting).
4. Resend or a similar email service, in week 6, together with your domain name.
5. PostHog or a similar tool for error logging, in week 8. Keep session recording off: you do not want
   recordings of people typing financial amounts.

## What it costs

| Item | Build weeks | From the pilot (1 Mar) |
|---|---|---|
| Database (Supabase) | 0 USD on the free plan | about 25 USD a month for the paid plan, because the free plan has no backups and pauses idle projects |
| Hosting | 0 | 0 |
| Email | 0 | 0 at this volume |
| Domain name | about 12 USD a year | same |
| Error logging | 0 | 0 |
| **Monthly total** | **about 1 USD** | **about 26–30 USD** |

One-time: an hour or two with a lawyer (ask for the fee first). Not in the beta: app-store fees, market
data, news feeds, payment processing.

## The fallback if code is not working by 24 January

If the tripwire in the plan fires, build the weekly loop in a no-code app builder (for example Glide) on
top of a spreadsheet-like table, at roughly 20–25 USD a month. Before you invite anyone, test privacy with
two accounts exactly as you would in code: member B must not be able to see member A's rows. If the tool
cannot guarantee that, it cannot hold members' data. The dates stay the same; the Checkpoint clock and the
amendments wait become manual ("come back after 48 hours").

## How the data is shaped

Every table that holds something a member typed has a `user_id` column and a row-level security rule that
says: *a member can see and change only rows whose `user_id` is their own.* That one rule, on every table,
is the whole privacy model.

| Table | One row is… | Comes from the workbook's… |
|---|---|---|
| `profiles` | a member: display name, weekly review day, time zone, start date, consent version and date | home tab |
| `rules` | one if-then rule: trigger, response, why, how often it is checked, status | rule engine tab |
| `rule_versions` | one wording of a rule: text, reason for the change, proposed at, effective at | new (the workbook overwrites) |
| `rule_moments` | one time a rule applied: which rule, when, followed or not | new (the workbook names "rule compliance" but has nowhere to record it) |
| `reviews` | one review: weekly, monthly, quarterly or annual; state check answer; opened and closed times | new |
| `decisions` | one decision: the sentence, what the member did, when the clock ends, the anchor answers, the verdict, the 90-day review date, the process score | checkpoint tab |
| `guardrails` | one guardrail and its status | charter tab |
| `doctrine_sections` | one section of the written doctrine, with its version | doctrine tab |
| `net_worth_entries` | one monthly line: date, total assets, total debts | dashboard tab |
| `monthly_numbers` | the six dashboard numbers the member typed at one monthly review | dashboard tab |
| `allocation_targets` | one asset class with its target share | portfolio tab |
| `holdings` | one position: account label, holding label, asset class, amount, and the review it was typed in | holdings tab |
| `briefing_issues`, `briefing_items` | a monthly issue and its headlines: tag, headline, publisher, link, date, bias. Written by you, readable by all members | new |
| `briefing_responses` | a member's answer to one headline | new |

Three rules about this data:

- **Calculate on the server or in the database, never trust the phone.** Whether 48 hours have passed is
  decided by the database's clock.
- **Keep, do not overwrite.** A changed rule is a new row in `rule_versions`. A corrected amount keeps the
  old one with a reason.
- **Collect less.** No account numbers, no logins to banks or brokers, no identity documents, no file
  uploads. An account label is a word the member chooses ("Retirement account").

## The security checklist (the never-cut part)

1. Row-level security is **on for every table**. Tables created by running SQL do not get it
   automatically; this is the most likely way an AI-written app leaks data. Ask your assistant to list
   every table with its policies, every week.
2. **The two-account test**, every time a table is added: create member A and member B; as B, try to read
   and to change A's rows, both in the app and with a direct request to the database. It must fail.
3. Only the "publishable" key is in the frontend. The secret (service) key never appears in the frontend
   or in this repository. Secrets live in the host's and the database's settings pages.
4. Run the database's built-in security checker before the pilot and before the beta. Zero warnings.
5. The paid plan with daily backups is on before the first real member signs in, and you have restored a
   backup once into the `dev` project.
6. You do not build a screen that lets you read an individual member's entries. For the beta scorecard you
   need counts, not content.
7. Write down what you would do if data leaked: who you tell, within how many hours, and how. One page.

## The phone path

- **Beta:** the web app, installable to the home screen. On Android the browser offers "Install". On an
  iPhone it is manual: Share → Add to Home Screen. Put that instruction, with a picture, in the welcome email.
- **Do not rely on the phone remembering the member.** iPhone browsers can clear a site's stored data after
  a week without a visit, which is exactly the gap between two weekly reviews. So: save every answer to the
  server the moment it is given, make signing in again painless (a link by email), and treat the weekly
  **email** as the reminder that always works.
- **No push notifications in the beta.** They are unreliable on iPhones for web apps, and research on
  investing apps links notifications to more trading. One weekly email is the whole reminder system.
- **App stores, later:** both stores have extra rules for finance apps (they may expect a registered
  business, not a personal account), both require in-app account deletion (which is why it is built in week
  7), the iPhone version needs a Mac, and first reviews can take weeks. Decide after the 90-day review.

## Working with an AI coding assistant when you are new to code

You are the product owner and the tester. The assistant writes the code. Your job is to know what "done"
looks like and to check it with your own hands.

**One session, one goal.** Start each session like this:

> Read CLAUDE.md and docs/plan.md. We are in week 3. Today's goal is: weekly review step 1 saves the state
> check. Before you write code, explain in plain words what you are going to build and how I will test it.

**During the session**

- Ask "explain that as if I had never coded" whenever a word is new. Keep a glossary in `docs/glossary.md`
  in your own words; ten words a week is plenty.
- Build in slices you can click: one screen, one button, one saved value. Not "the whole review".
- After every slice, test it yourself in the browser on your phone. Do not accept "it should work".
- When something breaks, paste the exact error message. Do not describe it.
- Never paste passwords, secret keys or real member data into a chat.

**End of every session**

- Ask: "What did we build, what is not finished, and what should I test before next time?"
- Ask it to commit and push the work, and read the summary of what changed.
- Write three lines in `docs/log.md`: what works now, what confused you, what is next. This is the file
  you will read when you come back after a week away.

**Once a week**

- Run the two-account test.
- Compare the week's "done when" in the plan with reality, and cut if needed.

**Design:** the screens are already drawn. When you build a screen, give the assistant the picture of that
screen and say "build this, with these exact words". Do not redesign while building; collect design ideas
in a list for after the beta.
