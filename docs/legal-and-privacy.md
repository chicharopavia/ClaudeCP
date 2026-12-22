# Legal and privacy: the lines, and what must exist before members sign in

> This is not legal advice. It is a builder's summary of research done by web search on 21 December 2026,
> written so that you can ask a lawyer better questions. Laws differ by country and change. A lawyer in
> **your** country must confirm every point before the pilot.

## The line between education and advice

Across the United States, the European Union, the United Kingdom, Mexico and Spain the test is roughly the
same: **something presented as suitable for one person's circumstances or portfolio is regulated investment
advice.** A disclaimer does not change that. Regulators look at what the product does, not at what it says
about itself. Software counts the same as a human. Some countries also regulate opinions on named
investments even when they are not personal.

So "education, not advice" has to be true in the design, not only in the footer.

| The app may | The app must never |
|---|---|
| Record what the member writes: rules, decisions, doctrine | Suggest a rule's threshold, a target allocation or a model portfolio |
| Calculate from the member's own numbers: shares, drift, net worth | Say or imply buy, sell, hold, rebalance now, or "this is too risky" |
| Flag against a threshold **the member set**, in neutral words ("past the trigger you set") | Use "recommended", "for you", "people like you", "members usually…" |
| Quote the member's own rule back to them | Give a verdict of its own on the member's portfolio |
| Show the same factual headlines to every member, with a link, filtered only by topics the member chose | Pick news because of what a member holds; comment on the merits of an investment; carry affiliate or sponsored links to brokers or funds |
| Teach general concepts, the same for everyone | Let you, a coach or an AI comment one-to-one on a member's holdings or decisions |

Two design choices follow directly from this table and are easy to get wrong later:

- **Setup copies, it does not propose.** The first-run flow copies what the member already wrote in their
  workbook. The app ships with empty targets and thresholds.
- **No AI that reads a member's portfolio or journal.** An assistant that answers "what should I do about
  my drift?" is exactly the thing the table forbids, however carefully it is prompted.

## Things outside the app that carry the same risk

- **Testimonials.** Only genuine ones, with permission, and never about returns or performance.
- **Your own posts and emails.** An opinion on a named stock, fund or coin in a newsletter is regulated in
  several countries even with no personalisation.
- **Community or coaching.** If you ever comment on an individual's portfolio in a group chat or a call,
  the app's careful design does not protect you. Decide your rule now and write it into the terms.
- **Referral money.** Accept none from brokers, funds or apps.

## Privacy: the short version

Members will type amounts, debts and decisions. In most privacy laws that is ordinary personal data rather
than a special protected category, but the ordinary duties are real, and at least one country (Mexico)
requires **express** consent for financial data. Build for the strict case:

| Duty | What it means in this app |
|---|---|
| Tell people what you collect and why | A privacy notice in plain language, linked from sign-up and from the account page |
| Get consent you can prove | A consent screen at first run; store the date and the version of the text they agreed to |
| Collect the minimum | No account numbers, bank or broker logins, identity documents, tax numbers or file uploads. Ask members not to write health or religious details in free-text fields |
| Let people leave with their data | "Export my data" and "Delete my account" in the app from the first pilot day |
| Protect it | Row-level security on every table, backups, two-factor sign-in on your own admin accounts |
| Be honest about what you can see | As the operator you can technically read the database. Say so, say that you will not look at individual entries, and do not build a screen for it |
| Have a plan for a leak | One page: how you would notice, whom you tell and how fast (some laws say 72 hours, some say 3 business days), what you tell members |
| Contracts with your suppliers | Accept the data-processing agreement of each service that stores member data (database, email, error logging) and keep a list of them |

A US-based operator should also ask the lawyer whether federal rules on safeguarding consumer financial
information reach a financial-education business; they may.

## What must exist before the pilot (1 March)

- [ ] Terms of use: education-only scope, no personal advice, the member decides and bears the outcome,
      who owns the course material, how either side ends the agreement.
- [ ] Privacy notice.
- [ ] The consent screen, with date and version stored.
- [ ] Export and delete, tested.
- [ ] The one-page incident plan.
- [ ] A list of suppliers that hold member data, each with its data-processing agreement accepted.
- [ ] The lawyer's answers to the five questions below, in writing.

## Five questions for the lawyer

Bring the design canvas and [product.md](product.md).

1. Given where I am based and where my members live, does anything in this product need a licence or a
   registration? Specifically: flags against thresholds the member set, and topic-filtered headlines.
2. What must the terms, the disclaimer and the consent say here, and in which language?
3. Which privacy laws apply, do I need to register anywhere, and what are my deadlines if data leaks?
4. May I run a community or coaching alongside the app, and what may I not say there?
5. I am building on a course workbook. Is my right to do that clear in writing? Are there limits on
   testimonials, pricing or performance claims when I start charging?

## A log worth keeping

Keep `docs/sources-log.md`: every news source you link to in a briefing, with the date you read its terms
and what they allow. Headline plus link is the defensible format in the United States and the European
Union; copying article text, images, or machine-written summaries of articles is where publishers have
won cases. For the beta, link only.
