# The product

## In one sentence

Members already built their financial system in the course workbook; the app keeps time for it, remembers
what they decided, and shows them whether they followed their own rules.

It is **not** a portfolio tracker, a budgeting app, a news feed, or an adviser. The workbook stays the
calculator. The app does the three things a spreadsheet cannot do:

| The workbook cannot… | So the app… |
|---|---|
| remind anyone of anything | sends one email a week and shows what is due |
| keep history (every cell overwrites the last) | keeps every decision, every rule version, every review |
| record whether a rule was followed | asks, once a week, "which rules had a moment, and did you follow them?" |

## What you asked for, and what the beta does with it

You asked for a place where people come **weekly** to upload decisions, update rules, monitor their
portfolio, and explore news. All four are in the beta, but three of them were reshaped. Here is why.

| You asked for | The beta does | Why it changed |
|---|---|---|
| A weekly visit | A weekly review of about 3 minutes that is about **behaviour only**: no money figures in it | Your own workbook sets the rhythm: money monthly, allocation quarterly, doctrine annually. It has no weekly cadence at all, and one of its pre-loaded rules is about *not* reacting to the market. A weekly look at portfolio value would train the exact reflex the course teaches people to resist. |
| Upload financial decisions | Members **type** a decision in one sentence; a 48-hour clock starts; the decision comes back for a process score after 90 days | "Upload" suggests files. Files (statements, screenshots) carry account numbers and are the most sensitive thing you could store. A sentence is enough, and it is what the workbook's decision log already asks for. |
| Update financial rules | Members propose an **amendment**; it takes effect 48 hours later and the old version is kept. New rules can be added at once | A rule that can be edited in the moment it binds is not a rule. A commitment tends to hold better when it is hard to undo in the moment; the wait is that idea in its smallest form. |
| Monitor assets and portfolio | Amounts the member types, updated at the **quarterly** review, shown against their own targets with an "as of" date. No prices, no gains or losses, no red or green | This is exactly what the workbook's portfolio tab does. Live prices would need paid data licences, would pull people toward checking, and would move you toward regulated territory. |
| Explore news for their assets and interests | A **monthly briefing**: at most five headlines with links, written once by you. Items about an asset class go to every member; an item about a field goes only to members who chose that field themselves. Each one names the bias it tends to pull. It ends | Many free news feeds forbid commercial or production use. News matched to what a person *holds* looks like personal advice. And a feed has no end, which is the opposite of what the course teaches. A short, finite, slightly old briefing is the lower-risk shape on all three counts. |

## The rhythm

| How often | How long | What it is about | Money shown? |
|---|---|---|---|
| Weekly (member picks the day) | about 3 minutes | Behaviour, not money: state check, rule moments, decisions, process scores | No |
| Monthly | 20 minutes | Net worth log, the six dashboard numbers, the rules the member linked to monthly numbers | Yes |
| Quarterly | 1 hour | Holdings amounts, allocation, drift against the member's own trigger | Yes |
| Annually | half a day | The written Doctrine and charter. **Not in the beta**: the Doctrine is a read-only page and one row is quoted each week | No |

A quiet week ("none of my rules had a moment") takes one minute, and that is a good week. There are no
streaks, points or badges, and no push notifications. The only reminders are about the member's own calendar.

## The five destinations

1. **Home**: what is due, the door to the Checkpoint, and the member's record in words ("Rule moments: 9 ·
   9 followed · 0 not followed", "3 urgencies not acted on"). No money figures.
2. **Decisions**: the Checkpoint and the decision log.
   - *At the impulse* (ten seconds): name the decision, answer the state check, and a 48-hour clock starts.
   - *After the 48 hours*, inside the next weekly review: "It passed. I did not act on it.", "I acted on it",
     or "I am still deciding", which opens the five anchors. The first anchor (whether the 48 hours have
     ended) is answered by the clock, never by a button.
   - *After 90 days*: score the process from 1 to 5. There is no field for gain or loss, on purpose.
3. **Rules**: the if-then rules with a count of how often each applied and was followed; amendments;
   guardrails; the Doctrine as a read-only document.
4. **Portfolio**: typed amounts, three buckets, drift in points, "Inside" or "Past the trigger", each
   stamped with the review date it comes from. When a row is past the trigger, the screen quotes the
   member's own rebalancing rule back to them. It does not say what to do.
5. **Briefing**: the monthly issue. Two possible answers per headline: "Noted — no action" or "This pulls
   at me", which opens the Checkpoint.

The beta has **one layout**, designed for a phone, that also works in a desktop browser. The design canvas
also shows desktop pages; they are a direction for later. Three screens exist only as desktop drawings (the
monthly review, the Doctrine, the first run); the beta builds them as one column.

## The rules of the beta, in one place

These are decisions, not suggestions. The drawn screens follow them, and so should the code.

**Decisions and the Checkpoint**
- A decision's text is fixed once its clock starts. A different decision starts its own clock.
- Closing an urgency and scoring a decision happen **only inside the weekly review**. Home and Decisions
  list what is due and link to the start of the review, so the state check always comes first.
- Every decision ends with one outcome: *Not acted on*; *acted on* (before or after the 48 hours ended);
  the anchors' verdict, *Wait* or *Proceed*, with its date; or *No Checkpoint run* for a decision logged
  afterwards. The record to be proud of is the count of urgencies not acted on.
- The five anchors: "See the verdict" saves the answers as one dated entry, and they cannot be changed on
  that screen. After a Wait, the anchors can be run again at the next weekly review; that adds an entry and
  keeps the old one. A No on the state check is a Wait and starts a new 48-hour clock.
- The verdict is arithmetic on the clock and the member's own Yes and No answers, and the screen says so.
  It is not the app's opinion of the decision.
- After a Proceed, "what I actually did" may stay empty and is asked again at the next weekly review.
- The 90-day process score is the one feature that arrives after the beta opens (by Fri 21 May). Until
  then, step 4 of the weekly review says "Nothing to score yet".

**Rules**
- A rule moment is recorded with the date of the review in which it was answered.
- "Followed" is the member's own mark, and it can be given before the THEN is finished (for example, a
  THEN that takes until the following month). That is a known honesty limit of the beta. The monthly
  review softens it by showing what the member wrote last month next to this month's number.
- Three rules can be **linked to a calculation**: the drift rule, the savings-rate rule and the debt rule.
  In setup the member says which of their own rules each one is, or "none". The app works out "applies"
  only for a linked rule that is Active. Every other rule is answered from memory, and a rule about the
  market is answered only if the member already knows it happened; the app never asks them to look it up.
- A rule changes only by amendment: its IF, its THEN, its status or its threshold. 48 hours, the old
  version kept, proposing again restarts the wait, and an amendment applies only to later moments.
- Allocation targets and the drift trigger change only at the quarterly review. The trigger is a number
  typed with the targets, not part of the linked drift rule: amending that rule changes its words, never
  the number the app checks. If a member amends the rule's words to another number, the quoted rule and the
  trigger differ until the next quarterly review, as they would in the workbook.

**Money figures**
- The weekly review, Home, Decisions and Rules show no money figures the app produced. A member's own
  words may contain an amount; the forms say "Amounts live in Portfolio."
- Money appears in the monthly review and on the Portfolio screens, always with its date. The monthly
  review shows the log and the trend; it shows no "change since last month" figure.
- "Portfolio funded" appears twice, each with its own date: worked out from the amounts typed at the
  quarterly review, and typed monthly from the workbook's dashboard.
- Between reviews an amount can only be **corrected**, with a written reason. A correction fixes what was
  typed for the review date; it is not an update, and the old amount is kept.

**The briefing**
- One issue a month, at most five items, written once by you. It opens when the member closes the month.
- Asset-class items go to every member. A field item goes only to members who chose that field on the
  Briefing page. Nothing is ever picked, ordered or hidden using a member's holdings, targets or decisions.
- Headline and link only. A headline may report market direction in words, never in figures, and never
  names a company, a fund or a ticker.

**Privacy and access**
- Sign-in is for invited addresses only, with a six-digit code sent by email.
- The Doctrine may hold what a member believes. The app asks for a separate, explicit agreement before it
  stores Doctrine text, and a member can use the app without one.
- You look at counts only. No screen and no saved query shows one member's entries.
- The weekly email can be switched off in "Account and your data", and every weekly email says so.

## What stays in the workbook

The cash-flow plan, the debt map, the capital timeline and the compounding calculator stay in the
workbook. That is roughly 400 formulas you do not need to rebuild or debug. Once a month the member types
four results from the workbook's dashboard into the app (the other two of the six numbers come from the net
worth log). That is a deliberate cost: two minutes of typing a month buys you weeks of build time.

There is no spreadsheet import in the beta. First-run setup is a guided copy-over ("bring your workbook"):
the rules (and which three are linked to numbers), guardrails, loudest bias, Doctrine, allocation targets
and the drift trigger, holdings amounts with their date, and review dates. Setup copies what the member
wrote. It proposes nothing.

## Where I would push back on the original idea

1. **"Weekly portfolio monitoring" works against your own course.** Experiments mostly find that people
   who see their returns more often take less risk, though some repeat studies did not find it; whether
   they also trade more is not established. Separately, a UK regulator's 2024 experiment with a test
   trading app found that push notifications raised the number of trades by about a tenth. Treat this as a
   sensible default rather than a law. The alternative is above: weekly is about behaviour, money keeps
   its monthly clock.
2. **"Web service and app service" at the same time doubles the work.** Build one responsive web app that
   installs to the phone's Home Screen. App stores add fees, review delays, a Mac for the iPhone build, and
   stricter rules for finance apps. Stores come after the beta, if the beta earns it.
3. **A product people use only when calm does not help them when they are not.** The real test of the
   Checkpoint is whether someone opens it at the moment of impulse. That is the riskiest assumption in the
   whole design, and no screen can prove it. The pilot has to.
4. **Members may not tell the truth in a tool their teacher runs.** "Not followed" is the most valuable
   entry in the system and the hardest to type. The design says so on the screen; the privacy notice has to
   say plainly what you can and cannot see; and you should never build a view of an individual member's
   entries for yourself.
5. **Retention, not features, is the risk.** A weekly visit with no money in it has to be worth opening.
   That is why the plan starts with a paper test that costs nothing: if graduates will not answer seven
   questions on four Sundays, an app will not change that.
6. **A first-time builder holding other people's financial information is a real responsibility.** The plan
   keeps the data small (typed amounts, no account numbers, no bank connections), makes privacy rules the
   first thing built, and includes two tripwires with a no-code fallback.

## The assumptions that could sink it

| Assumption | How the plan tests it |
|---|---|
| Graduates will do a short weekly review | Paper test, four Sundays in January; decision on Fri 5 Feb |
| They open the Checkpoint when a decision feels urgent | Pilot and beta: share of members who use it at least once in six weeks |
| They record "Not followed" honestly | Beta: share who record at least one |
| Their workbook is actually filled in | Ask in the paper-test invitation; setup is the first thing pilot members do |
| You can ship a private, working app in 12 weeks | Tripwires on Sun 24 Jan and Sun 14 Feb; the cut order; the never-cut list |

## How to read the design canvas

The canvas is a private design file with 21 screens: 13 for the phone and 8 for the desktop, plus the two
navigation bars they share. It is a drawing you can click through, not the app.

- It shows one invented member on one evening, Sunday 27 December 2026. Two screens show another moment and
  say so in their titles: the Checkpoint at the impulse (Wed 23 Dec, 19:40) and the monthly review (as on
  Sat 2 Jan 2027). Every name, amount and headline is sample data, and headlines carry a placeholder
  instead of a publisher.
- Answers that look already chosen are that sample member's. In the built app every question starts
  unanswered.
- Each screen keeps its own sample state. What you tap on one screen does not carry over to the next.
- Some buttons lead nowhere because their screen is not drawn: "Account and your data", "Add a rule",
  "Change your fields", "Read the terms", "Read the privacy notice", "Open at the publisher", the older
  briefing issues, "Print or save as PDF". On the first-run screen, "Agree and continue" jumps to Home and
  skips setup steps 2 to 6. The missing screens are listed in
  [plan.md](plan.md#screens-that-are-not-drawn-yet).
- On the monthly review the typed fields still look editable after "Close the month". In the built app a
  closed month cannot be edited; an amount can only be corrected, with a reason.
- Phone screens and desktop pages link to each other in a few places (for example, from the phone to the
  desktop Doctrine), because only one of the two was drawn.
- The canvas may quote the course's own wording. This repository must not: the Design notes at the end of
  [build-guide.md](build-guide.md) say where the built app gets those words.
