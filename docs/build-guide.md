# Build guide for a first-time builder

> What this guide says about the database service's rules and limits was read in that service's own
> documentation in December 2026. Where it says "reported" or "not checked", the fact comes from web search
> summaries and was not confirmed on the vendor's own page. Prices change: check the current pricing page
> before you rely on a number or pay for anything.

## The four pieces, in plain words

| Piece | What it is | What we use | Why this one |
|---|---|---|---|
| **Frontend** | The screens members see and tap | One web app built with React and TypeScript (project created with Vite), styled with Tailwind and the shadcn/ui components | The most common setup there is, so an AI assistant writes it well and every error message has been seen before |
| **Backend and database** | Where the data lives and who is allowed to see it | Supabase: a hosted Postgres database with sign-in built in | Sign-in, the database, the privacy rules and scheduled jobs (tasks the database runs by itself at set times) in one place, with one dashboard to learn |
| **Hosting** | The computer that serves the app at a web address | A static host (Netlify or Cloudflare Pages) whose own terms allow a business site on the plan you choose | The app is just files; nothing to maintain. Read the host's terms before the pilot: for neither host was it confirmed that the free plan allows a business site |
| **Email** | The sign-in emails and the weekly email | An email service connected to your own domain (for example Resend) | The database's built-in email is for testing only: it reaches only addresses on your own organisation's team, about two messages an hour for the whole project |

There is **one** app, with one layout. It is built for the phone, also works in a desktop browser, and can
be added to the phone's Home Screen like an app (see [the phone path](#the-phone-path)). There is no
separate mobile codebase and no separate desktop layout in the beta.

**Sign-in** is a six-digit code sent by email and typed into the app. Only invited addresses can sign in:
public sign-up is switched off and you add each member yourself. Why a code and not a link is explained in
[the phone path](#the-phone-path).

**Free hosting plans limit how often you publish.** Each publication of the app to its web address is called
a deploy (the host first "builds" the files, then puts them online). Cloudflare Pages allows 500 builds a
month on its free plan. Netlify's free plan is reported as about 20 production deploys a month (300 credits
at 15 each), after which the site is unavailable until the next month. Check the current page, and do not
publish to the real address after every small change: try the work on your computer or on the host's
preview address first.

Use whatever versions today's project templates give you, write them down once (your assistant will "pin"
them), and do not upgrade anything during the 12 weeks unless something is broken.

## On your computer, before week 1

About an hour in the preparation fortnight (Tue 22 Dec – Sun 3 Jan), listed in the plan under
[Preparation](plan.md#preparation). Four things to install:

- **Node.js**: runs the app on your own computer while you build it.
- **git**: keeps the history of every change and sends it to GitHub.
- **A code editor**: a program for looking at the project's files. You will read in it more than type.
- **The AI coding assistant**: the program that writes the code with you. Install it first and let it help
  you with the other three.

Done when: in the terminal (the window where commands are typed), `node -v` and `git --version` each print
a version number, and the assistant can open this repository's folder and read `CLAUDE.md`.

## Accounts to create

Use one dedicated email address for the project, turn on two-factor sign-in on each account, and keep the
passwords in a password manager. Everything is free to start except the assistant's subscription and the
domain name; the database's paid plan starts in week 8.

1. **GitHub** (you have it; this repository). Make the repository private by Sun 3 Jan, before the first
   line of app code: GitHub → Settings → General → Danger Zone → Change visibility.
2. **The AI coding assistant**: a paid subscription.
3. **Supabase: one project now, called `dev`.** Everything in weeks 1–7, the real web address included,
   uses `dev` and test members only. In its sign-in settings, switch public sign-up off and add test
   members by hand. A free project pauses after about a week without use; "Resume project" in the
   dashboard brings it back.
   - **`prod`, the project for real members, is created in week 8 (22–28 Feb) in a second organisation of
     its own**, and that organisation goes on the paid plan. An organisation is the group a project sits
     in, and the plan belongs to it: free and paid projects cannot share one, and a second project inside
     a paid organisation costs extra.
   - **The region** is where the database sits. It decides where members' data is stored and cannot be
     changed later. `dev` holds only test data, so any nearby region will do. `prod`'s region is chosen
     after the lawyer's first meeting, by law first and distance second. If the data must stay in one
     jurisdiction, choose a specific region, not a general one: the general "Europe" region includes London
     and Zurich, which are outside the European Union.
4. **Netlify or Cloudflare** (hosting).
5. **A domain name and an email service** (Resend or similar), **in the preparation fortnight**. Buy the
   domain, add the records the email service shows you to the domain's settings, and wait until the service
   says "verified" (it can take a day). In week 1, point `dev`'s sign-in emails at it.
   - Why so early: until an email service is connected, the database's built-in email reaches only
     addresses on your own organisation's team, about two messages an hour for the whole project. A second
     test member could not sign in, and the week-2 privacy test needs one. If the domain is not verified
     in time, add your second test address to the `dev` organisation's team and live with two emails an hour.
   - With your own email service connected, sign-in emails still have an hourly limit of their own (about
     30 an hour; check the current number in the sign-in settings). Raise it in `prod` in week 8. If you
     do not, the invitations of Fri 26 Mar go out in two batches a day apart.
6. **PostHog or a similar tool for error logging** (a list of the errors the app runs into on members'
   phones), in week 8. Switch on error tracking only. Keep session recording off (you do not want recordings
   of people typing financial amounts), and keep automatic capture of page views and clicks off: rule 6 in
   [CLAUDE.md](../CLAUDE.md) forbids any record of how often a member opens the app. Ask the assistant to
   show you both settings, and check them yourself in the tool's own settings page.

## What it costs

| Item | Build weeks 1–7 | From week 8 (22 Feb) |
|---|---|---|
| AI coding assistant | a paid subscription, from the preparation fortnight: often about 20 USD a month at the entry level and more with heavy use (not checked; see its pricing page) | same |
| Database (Supabase) | 0: `dev` on the free plan | about 25 USD a month for `prod`'s organisation on the paid plan (check the current page), because the free plan has no automatic backups and pauses projects that are not used. `dev` stays free |
| Hosting | 0 | 0, inside the free plan's monthly limit |
| Email | 0 | 0 at this volume (the free plan is reported as about 100 emails a day) |
| Domain name | about 12 USD a year (not checked) | same |
| Error logging | 0 | 0 |
| **Monthly total** | **about 1 USD plus the assistant** | **about 26–30 USD plus the assistant** |

- The zeros for hosting, email and error logging are free plans as reported. Check each current page.
- The paid plan starts when `prod` is created in week 8, a week before the pilot, not on 1 Mar.
- If `dev` and `prod` shared one paid organisation, the second project would add about 10 USD a month
  (check the current page). Two organisations avoid that.
- If you switch to the fallback below, its monthly price replaces the database row.
- One-time: the lawyer, in two steps. A first meeting in the week of 4 or 11 Jan, and a written review of
  the terms, privacy notice and consent wording (sent Mon 15 Feb, answer due Fri 26 Feb). Ask for a fixed
  fee for both before you agree; expect more than the cost of an hour or two.
- Not in the beta: app-store fees, market data, news feeds, payment processing.

## The fallback if code is not working by 24 January

A tripwire is a test with a date: if it fails, you change course that day. Tripwire 1 in
[the plan](plan.md) is Sun 24 Jan: sign-in, one private saved form on a real web address, the two-account
test passes (member B cannot see or change member A's rows), and week 3 is done or a cut is taken. If it
fails, stop coding and build the weekly loop in a no-code app builder (for example Glide) on top of a
spreadsheet-like table. The dates stay the same.

A fallback you have never opened is not a fallback. **In the preparation fortnight, or in the week of
4 Jan at the latest, spend two hours with the builder** and write the results at the end of this section.

On the builder's own pricing page, check:

- which of its products a new app is built in (the example is reported to sell two separate ones now);
- how many members the entry plan allows, and with which email addresses (the example's lower plans are
  reported to accept only personal addresses, so a member with a work address could be locked out);
- that row privacy, meaning each member sees only their own rows, is included in that plan;
- the real monthly price. It is reported as roughly 25 USD, and row privacy is often a paid feature.

The two-hour test must show four things:

1. The two-account test passes. If it fails, this tool cannot hold members' data. Choose another, or
   accept that there is no fallback.
2. It can store a start time the member cannot edit and keep a step closed until 48 hours later.
3. It can export and delete one member's rows.
4. It can send one scheduled email.

What becomes manual. The Checkpoint is the app's 48-hour wait: a member logs an impulse, a clock runs, and
only then do five questions called the anchors open. If point 2 fails, that clock and the 48-hour wait on
rule amendments become waits on the member's honour ("come back after 48 hours"). That breaks one line of
the plan's [never-cut list](plan.md#what-is-never-cut), so write the exception there and tell members. If
point 3 or 4 fails, you do that part by hand: export or delete on request, the weekly email sent by you.

> Tool: … · monthly price: … · 1: … · 2: … · 3: … · 4: …

## How the data is shaped

Every table that holds something a member typed has a `user_id` column and two settings. Together they are
the privacy model.

- **A grant** says who may use the table at all. It goes to signed-in members only, never to anonymous
  visitors (people who are not signed in).
- **A row-level security policy** says which rows. It reads: *a member can see and change only rows whose
  `user_id` is their own.*

A table without a grant refuses every request with error `42501`, and new projects are reported to create
tables without one. The right fix is a grant to signed-in members. The wrong fix, which an assistant may
offer, is a grant to everyone. The two tables that hold the briefing itself (`briefing_issues` and
`briefing_items`) are the one exception to the `user_id` rule: you write them, and members can only read
them.

| Table | One row is… | Comes from the workbook's… |
|---|---|---|
| `profiles` | a member: display name, time zone, start date, weekly review day, monthly and quarterly review dates, loudest bias, portfolio target amount, briefing fields chosen, weekly email on or off | home tab |
| `consents` | one agreement: which text (terms, privacy notice, or the separate agreement to store the member's written Doctrine), which version, when | new |
| `rules` | one if-then rule: its number, why it exists, how often it is checked, and which calculation it is linked to (drift, savings rate, debt, or none). Its wording lives in `rule_versions` | rule engine tab |
| `rule_versions` | one version of a rule's wording: IF, THEN, status and the member's own threshold where the rule has one, with the reason for the change, proposed at, effective at. The rule as it stands is the latest version whose effective time has passed; the database works that out, so nothing is copied and nothing is overwritten | new (the workbook overwrites) |
| `rule_moments` | one time a rule applied: which rule, the date of the review in which it was answered, followed or not | new (the workbook names "rule compliance" but has nowhere to record it) |
| `reviews` | one review: weekly, monthly or quarterly; the state check answer (the Yes or No that opens the weekly review); opened and closed times | new |
| `decisions` | one decision: the sentence (fixed once its clock starts), when the clock started and ends, and its outcome: `48h passed` (still open), `Not acted on`, acted before or after the 48 hours ended, the anchors' verdict with its date, or `No Checkpoint run`. The 90-day review date and process score are added in April | checkpoint tab |
| `anchor_runs` | one run of the five anchors on a decision: the answers, the verdict (`Wait` or `Proceed`), the date. A later run is a new row | checkpoint tab |
| `guardrails` | one guardrail and its status | charter tab |
| `doctrine_sections` | one section of the written Doctrine, with its version. Stored only after the member's separate agreement; the app works without it | doctrine tab |
| `net_worth_entries` | one monthly line: date, total assets, total debts | dashboard tab |
| `monthly_numbers` | the six dashboard numbers of one monthly review: four typed by the member, two carried over from the net worth log | dashboard tab |
| `allocation_targets` | one asset class with its bucket and its target share, and the setup or review it was typed in. The member's drift trigger, in points, is saved with each set of targets; it is not the wording of the linked drift rule, and an amendment never changes it | portfolio tab |
| `holdings` | one position: account label, holding label, asset class, amount, the date it is true, inside or outside the allocation, and the setup or review it was typed in | holdings tab |
| `briefing_issues`, `briefing_items` | a monthly issue and its headlines, five at most: asset class or field, headline, publisher, link, date, bias. An asset-class item is shown to every member, a field item only to members who chose that field. Nothing is picked, ordered or hidden using a member's holdings, targets or decisions | new |
| `briefing_responses` | a member's answer to one headline | new |

Three rules about this data:

- **The database decides, never the phone.** Whether 48 hours have passed is decided by the database's
  clock. Time columns (when a clock started and ends, when an amendment was proposed and takes effect, when
  a review closed) are written only by the database; the phone never sends them. In `prod` the waits are
  48 hours and 90 days. Short test times exist only in `dev`, set in one named place.
- **Keep, do not overwrite.** A changed rule is a new row in `rule_versions`. A corrected amount needs a
  written reason and keeps the old one. The history tables (`rule_versions`, `rule_moments`, `anchor_runs`,
  `consents` and closed `reviews`) accept new rows but no change and no deletion. Deleting the whole
  account is the one exception: it removes every row and the sign-in record.
- **Collect less.** No account numbers, no logins to banks or brokers, no identity documents, no file
  uploads. An account label is a word the member chooses ("Retirement account"). No table records when a
  member opens the app.

## The security checklist (the never-cut part)

These items stand behind the plan's [never-cut list](plan.md#what-is-never-cut).

1. **Grants and policies on every table.** Row-level security is on for every table, and the grant goes to
   signed-in members only. Tables created by running SQL (the language in which the database takes
   instructions) do not get row-level security automatically, which is an easy way for an AI-written app
   to leak data. Ask your assistant to list every table with its grants and policies, every week.
2. **The two-account test is a script.** In week 2, ask the assistant for one script that prints one line
   per table and action, using only the publishable key (the key that is allowed in the browser; item 4).
   Member A adds one row to every table and reads it back ("A sees 1 row"). Member B tries to read, add
   under A's `user_id`, change and delete A's rows. A visitor who is not signed in tries to read. Every B
   line and every visitor line must say "blocked" or "0 rows", and a table with no lines is a failed test.
   The two briefing tables are the exception: a signed-in member may read them, so there the lines that
   must say "blocked" are every attempt by A or B to add, change or delete, and the visitor's read.
   A and B are test accounts with passwords, made in the `dev` dashboard; the passwords live in `.env`, a
   file on your computer that git is told to ignore. Run it every week and every time a table is added,
   and paste the output into `docs/log.md`. Also look once in the app as B: A's rules must not be there.
3. **Only invited addresses can sign in.** Public sign-up is off in `dev` and in `prod`. Test it: an
   address you did not add cannot get in.
4. **Only the publishable key is in the frontend.** Anyone can read it, and it reaches only what the
   grants and policies allow. The secret key bypasses row-level security: it never appears in the
   frontend, in this repository or in a chat. Secrets live in the host's and the database's settings
   pages. Older tutorials use two older keys called `anon` and `service_role`; the vendor is retiring
   them in early 2027, and an instruction to copy a long key beginning with `eyJ` was written for them.
5. **`prod` is checked before anyone is invited.** Before the pilot you run the two-account script against
   `prod` yourself, with two test members made there, and the database's built-in security checker. Zero
   warnings. Run the script in your own terminal window, not through the assistant: it asks for the two
   test passwords as it starts, and for `prod` they are never saved in a file. Delete the two test members
   once it has passed and the restore of item 6 is done; make new ones when you run it against `prod`
   again in week 12. Run the checker again before the beta.
6. **Backups are on and one restore is practised, in week 8.** `prod` is on the paid plan with daily
   backups from its first day. Before the pilot, while `prod` holds only test accounts: add a test row,
   restore yesterday's backup from the dashboard, and confirm that the row is gone and the test accounts
   are still there. A dashboard restore always goes back onto the same project, never into `dev`; the
   project is offline while it runs, and everything typed since the backup is lost. Create `prod` and
   its two test members early in the week: the first backup exists only a day later, and it holds only
   what was there when it was taken. Do not practise with "Restore to a new project": it makes a
   separately billed copy whose scheduled jobs start at once and cannot be paused first, so a copy could
   send the weekly email a second time.
7. **The email job sends only from the live project.** A setting in the database names the live project,
   and the job checks it before it sends. A copy, or `dev`, can then never email members.
8. **Deleted data and backups.** Backups keep deleted data for a few days (about 7 on the plan described),
   and the privacy notice says so. Keep a list of deleted accounts: the date and the account's id, a
   random string the database gives each account, never a name or an address. After any restore, delete
   again every account removed since that backup was taken. An entry can go once the backups no longer
   hold that account.
9. **No owner view of a member.** You do not build a screen or save a query (a question put to the
   database) that lets you read one member's entries, and you do not open members' tables in the `prod`
   dashboard. The beta scorecard needs counts, not content: six saved queries, each returning one number,
   written in April.
10. **An incident plan, one page.** What you would do if data leaked: who you tell, how, and how fast
    (your lawyer confirms the deadline; see [legal-and-privacy.md](legal-and-privacy.md)). It names the one
    trusted person who has emergency access to the accounts. The privacy notice mentions that person too.

## The phone path

- **Beta:** the web app, installable to the Home Screen. On Android the browser offers "Install". On an
  iPhone it is manual: Share → Add to Home Screen. Put that instruction, with a picture, in the welcome email.
- **Do not rely on the phone remembering the member.** An iPhone's browser can delete a site's stored data
  after seven days of browser use without a visit to the site. Apps on the Home Screen are reported to be
  exempt, but not every member will install. So: save every answer to the server the moment it is given,
  make signing in again painless, and treat the weekly **email** as the reminder that always works.
- **Sign-in is a six-digit code typed into the app, not a link.** An emailed link signs in only the
  browser that opens it, and on an iPhone that is reported to be the browser, not the app on the Home
  Screen: the member would be signed in in one place and still signed out in the other. A code is typed
  where the member already is. Test it in week 1 on a real iPhone: install, sign out, sign in again from
  the Home Screen icon. For the same reason the link in the weekly email opens the browser, and a member
  who is signed out there is asked for a code.
- **This product does not use push notifications** (rule 4 in [CLAUDE.md](../CLAUDE.md)). A UK regulator's
  experiment with a test trading app is reported to have found that push notifications raised the number
  of trades. On iPhones they would also work only after the member added the app to the Home Screen
  (iOS 16.4 or later) and allowed them. One weekly email, which the member can switch off, is the whole
  reminder system.
- **App stores, later:** both stores have extra rules for finance apps. Apple's guidelines say an app for
  investing or money management should be submitted by a legal entity that provides the service, not by
  an individual, and they mention licensing; Google is reported to ask for an organisation account. Apple
  requires account deletion inside the app and Google is reported to as well, which is why it is built in
  week 7. The iPhone version needs a
  Mac. A first release can take weeks: Apple says it reviews 90% of submissions in under 48 hours, but a
  new personal Google Play account is reported to need a closed test with at least 12 testers for 14 days
  before it may publish. Decide after the 90-day review on Thu 24 Jun 2027.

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
- Write three lines in `docs/log.md`: what works now, what does not, what to test next. This is the file
  you will read when you come back after a week away.

**Once a week**

- Run the two-account script and paste its output into `docs/log.md`.
- Compare the week's "done when" in the plan with reality, and cut if needed, in the order under
  [What gets cut first](plan.md#what-gets-cut-first).

**`dev` and `prod`**

- The assistant works only in `dev`. It never asks for, stores or uses a `prod` key or password, and it
  never reads `prod` rows.
- Every change to tables, grants and policies is saved in the repository as a file called a migration.
  Changes reach `prod` only through one command that applies those files. The assistant gives you the
  command; you run it and type `prod`'s database password yourself.
- Three things are not in those files, and you set them in `prod` by hand in week 8: the sign-in settings,
  the email service, and the key the scheduled email job uses. Then come checklist items 5 and 6, and only
  then does the web address point at `prod`. After that, new work is still built and tried in `dev` first.
- Rehearse the command once in week 5 on a throwaway free project, so week 8 is not the first try. Delete
  the throwaway afterwards: the free plan allows two projects in all.
- Before week 8, ask the assistant to show you the one place where the short test times are set, and
  check that `prod` cannot use them.

**Design:** most screens are drawn, for one phone-first layout. Three are drawn only for a desk (monthly
review, Doctrine, first-run setup): build each as one column. Separate desktop layouts come after the
beta. For a drawn screen, show the assistant the picture in the chat (never save a picture of the canvas in
the repository) and say "build this, with these exact words". The plan lists the
[screens that are not drawn yet](plan.md#screens-that-are-not-drawn-yet): for those you write the words
yourself and check them against rule 3 in [CLAUDE.md](../CLAUDE.md). Do not redesign while building; put
design ideas in `docs/ideas.md` for after the beta.

**The course's own words** are the one exception to "these exact words", because rule 10 in
[CLAUDE.md](../CLAUDE.md) keeps them out of the repository. They are the course's name and every sentence
the canvas takes from the workbook: the line under each page title, the state-check question, the anchor
questions, the protocol steps, the verdict lines, the quotations, the ground-rules paragraph and the
footer line. None of them is typed into the code. Ask the assistant to leave a named gap for each one and
to read the words from settings: a settings file on your computer that git is told to ignore, and the
same names on the host's settings page. You type the words into both yourself. They are not secrets,
since anyone who opens the app can read them; they are only kept out of the repository. The same goes for
the name under the Home Screen icon and for any email text that carries the course's name. This starts in
week 1 (the name on the sign-in screen) and matters most in weeks 3 to 5.

Rule 10 is yours to change, not the assistant's. Once the repository is private and you have answered
[open question 1](plan.md#open-questions-only-you-can-answer) (whose programme this is), you may decide
that the app's code can hold these words after all. If you do, rewrite the rule yourself and note it in
`docs/log.md`. Until then, the settings keep the rule and the build working together.
