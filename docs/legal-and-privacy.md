# Legal and privacy: the lines, and what must exist before members sign in

> This is not legal advice. It is a builder's summary of research done by web search on 21 December 2026,
> written so that you can ask a lawyer better questions. None of it was read in the text of a law or on a
> regulator's own page; "is reported" below means "according to summaries found by search". Laws differ by
> country and change. A lawyer in **your** country must confirm every point before the pilot (the first five
> members, from Mon 1 Mar 2027).

## The line between education and advice

In the European Union (Spain included) and Mexico, regulated investment advice is reported to mean a
personal recommendation: **something presented as suitable for one person's circumstances or portfolio.**
The United Kingdom and the United States are reported to draw the line wider: an opinion on the merits of a
particular investment can be regulated without being personal, unless an exemption for general publications
applies. Personalisation is therefore the line this product must never cross, not the only line. A
disclaimer is reported not to change that: regulators are said to look at what the product does, not at
what it says about itself, and to treat software like a human adviser. Where the line runs for you is
question 1 for the lawyer.

So "education, not advice" has to be true in the design, not only in the footer.

| The app may | The app must never |
|---|---|
| Record what the member writes: rules, decisions, and their Doctrine (the member's own written principles) | Suggest a rule's threshold, a target allocation or a model portfolio |
| Calculate from the member's own numbers: shares, drift (how far a share has moved from the member's own target), net worth | Say or imply buy, sell, hold, rebalance now, or "this is too risky" |
| Flag against a threshold **the member set**, in neutral words ("past the trigger you set") | Use "recommended", "for you", "people like you", "members usually…" |
| Quote the member's own rule back to them | Give a verdict of its own on the member's portfolio |
| Show `Wait` or `Proceed` for a decision the member named (the Checkpoint verdict), worked out only from the 48-hour clock and the member's own Yes/No answers, with a line on the screen saying it is what those add up to, not an opinion | Give an opinion of its own on a decision, or add words that encourage acting on it |
| Publish one briefing a month, written once by you. Asset-class items go to every member; a field item (a headline about an area of interest, not an asset class) goes only to members who chose that field themselves. Headline and link only; market direction in words, never in figures | Pick, order or hide news using a member's holdings, targets or decisions; name a company, fund or ticker; comment on the merits of an investment; carry affiliate or sponsored links to brokers or funds |
| Teach general concepts, the same for everyone | Let you, a coach or an AI comment one-to-one on a member's holdings or decisions |

Three design choices follow directly from this table and are easy to get wrong later:

- **Setup copies, it does not propose.** The app ships with empty targets and thresholds, and the member
  types in what their workbook holds, rule by rule. Tell the lawyer one thing plainly: the workbook itself
  pre-fills nine rules with default thresholds, which members may keep or change, so many members will copy
  a default and not a number of their own. That is part of question 1.
- **The verdict is a sum, not an opinion.** In the Checkpoint the member names a decision that feels
  urgent, a 48-hour clock runs, and five Yes/No questions (the anchors) follow. The first is answered by
  the clock, never by the member; the member answers the other four. "See the verdict" saves the answers
  as one dated entry, and they cannot be changed on that screen. Because `Proceed` can appear under a
  decision such as a sale, the verdict is also part of question 1.
- **No AI that reads a member's portfolio, decisions, rule moments or Doctrine.** (A rule moment is a time
  one of the member's rules applied, with their own mark of whether they followed it.) An assistant that
  answers "what should I do about my drift?" is exactly the thing the table forbids, however carefully it
  is prompted.

## Things outside the app that carry the same risk

- **Testimonials.** Only genuine ones, with permission, and never about returns or performance.
- **Your own posts and emails.** An opinion on a named stock, fund or coin in a newsletter is reported to be
  regulated in some countries (the United Kingdom and the United States among them) even with no
  personalisation. Ask before you write one (question 3).
- **Community or coaching.** If you ever comment on an individual's portfolio in a group chat or a call,
  the app's careful design does not protect you. Decide your rule now, check it with the lawyer
  (question 3) and write it into the terms.
- **Referral money.** Accept none from brokers, funds or apps.

## Privacy: the short version

Members will type amounts, debts and decisions. Most privacy laws are reported to treat that as ordinary
personal data, not a specially protected kind, but the ordinary duties are real, and Mexico's law is
reported to require **express** consent for financial data (ask the lawyer if any member lives there). One
part is different: the Doctrine may hold religious or philosophical beliefs, and data that reveals such
beliefs is likely a specially protected kind in several places, needing its own explicit consent. Build for
the strict case:

| Duty | What it means in this app |
|---|---|
| Tell people what you collect and why | A privacy notice in plain language, linked from the invitation email, the consent screen and the account page ("Account and your data") |
| Get consent you can prove | A consent screen at first run; store the date and the version of the text they agreed to |
| Ask separately for belief statements | A separate, explicit agreement at step 4 of first-run setup, before any Doctrine text is stored. A member can use the app without a Doctrine. The wording is question 6 for the lawyer |
| Collect the minimum | No account numbers, bank or broker logins, identity documents, tax numbers or file uploads |
| Let people leave with their data | "Export my data" and "Delete my account" in "Account and your data" from the first pilot day. Backups keep deleted data a few days longer (about 7 on the paid plan described in the [build guide](build-guide.md); check the current page). The privacy notice says so. You keep a list of deletions (the date and the account's id, a random string, never a name or an address) and delete again after any restore |
| Let people stop the email | The weekly email can be switched off in "Account and your data". Every weekly email says so and gives your name and a way to reach you |
| Protect it | Sign-in for invited addresses only: public sign-up is off and you add each address yourself. Every table gives access to signed-in members only and limits rows to their owner (row-level security). A script in which a second member and a signed-out visitor try to reach the first member's rows (the two-account test) checks that every week. Backups, with one restore practised. Two-factor sign-in on your own admin accounts. The AI coding assistant works only in the test database (`dev`) and never reads real members' rows |
| Be honest about who can see it | As the operator you can technically read the database. Say so on the consent screen and in the privacy notice, say that you will not look at individual entries, and build no screen or saved query for it: your own numbers are counts only. One trusted person has emergency access in case you cannot act; the privacy notice mentions them too |
| Say where the data sits | The region chosen for the real members' database (`prod`, created in build week 8, 22–28 Feb) decides where the data is stored and cannot be changed later. Choose it after the lawyer's first meeting (question 2) and name it in the privacy notice |
| Have a plan for a leak | One page, the incident plan: how you would notice, whom you tell and how fast (the European Union's and United Kingdom's rule is reported as 72 hours to the regulator; Brazil's as 3 business days to the regulator and to the people affected; your lawyer confirms which applies to you), what you tell members, and who the person with emergency access is and what they do |
| Say what happens if it closes | A paragraph in the terms: if the app or the programme closes, members get 30 days' notice, export stays available, and everything is deleted on a stated date |
| Contracts with your suppliers | Accept the data-processing agreement (the supplier's standard contract for handling your members' data) of each service that stores member data (database, email, error logging) and keep a list of them |

## What must exist before the pilot (1 March)

If the lawyer's written answer has not arrived by Fri 26 Feb, the pilot moves.

- [ ] The first meeting's answers to questions 1 and 2, noted in `docs/log.md`.
- [ ] Terms of use: education-only scope, no personal advice, the member decides and bears the outcome,
      who owns the course material, how either side ends the agreement, and the closing-down paragraph.
- [ ] Privacy notice: what is collected and why, who can technically see it (you and the person with
      emergency access), where the database sits, and how long backups keep deleted data.
- [ ] The consent screen, with date and version stored, and the separate agreement for Doctrine text.
- [ ] The terms, the privacy notice and the consent wording sent to the lawyer by Mon 15 Feb, and the
      lawyer's written answer by Fri 26 Feb.
- [ ] An address you did not invite cannot sign in.
- [ ] Export and delete, tested: delete removes every row and the sign-in record.
- [ ] The weekly email can be switched off in "Account and your data", and every weekly email says so and
      gives your name and a way to reach you.
- [ ] The one-page incident plan, naming the one trusted person with emergency access.
- [ ] Backups on, and one restore practised onto `prod` in build week 8, while it holds only test accounts.
- [ ] The two-account test run once against `prod`, with its output pasted in `docs/log.md`.
- [ ] A list of suppliers that hold member data, each with its data-processing agreement accepted.

## Questions for the lawyer

The lawyer comes in twice. Ask for a fixed fee before you agree. Bring the design canvas and
[product.md](product.md). Some screens the lawyer may ask about, such as the account page, are not drawn
yet: see [plan.md](plan.md#screens-that-are-not-drawn-yet).

**First meeting, in the week of 4 or 11 Jan.** Questions 1 and 2 can stop or reshape the build, so they
come first; 3 and 4 follow if there is time, and go into the written review if there is not.

1. Given where I am based and where my members live, does anything in this product need a licence or a
   registration? Is the line here personalisation only, or wider? Specifically:
   - flags against thresholds the member set;
   - the Checkpoint verdict, `Wait` or `Proceed`, computed from the clock and the member's own Yes/No
     answers about a decision such as a sale;
   - headlines chosen by topic: asset-class items for every member, field items only for members who chose
     that field;
   - the course workbook pre-fills nine rules with default thresholds that members may keep or change, and
     the app copies whatever the member has.
2. Which privacy laws apply, do I need to register anywhere, and in which country or region may the
   database sit?
3. May I run a community or coaching alongside the app, and what may I not say there or in my own posts?
4. I am building on a course workbook. Is my right to do that clear in writing? Are there limits on
   testimonials, pricing or performance claims when I start charging?

**Written review: you send the terms, the privacy notice and the consent wording by Mon 15 Feb; the answer
is due Fri 26 Feb.**

5. What must the terms, the disclaimer and the consent say here, and in which language? Is the
   closing-down paragraph enough? What must my weekly reminder email contain (for example a postal
   address), beyond my name, a way to reach me and the way to switch it off? May the monthly briefing
   show a publisher's headline with a link to the article?
6. Members' Doctrine text may state religious or philosophical beliefs. Is that specially protected data
   where my members live, and what must the separate agreement say?
7. What are my deadlines if data leaks? Is it enough to say that backups keep deleted data for a few days,
   and to name one person with emergency access? If I am based in the United States: do federal rules on
   safeguarding consumer financial information reach a financial-education business?

## A log worth keeping

Keep `docs/sources-log.md`: every news source you link to in a briefing, with the date you read its terms
and what they allow. Headline plus link is reported to be the lower-risk format in the United States and the
European Union (the EU press publishers' right is reported to leave out links and "very short extracts",
which each country defines differently). Copying article text or images is where publishers are reported to
have won. Machine-written summaries are reported to be still before the courts: a US judge let such a claim
go ahead in November 2025 without deciding it, and no ruling from the EU's top court was found by late 2026.
For the beta, link only.
