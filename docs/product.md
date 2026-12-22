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
| Update financial rules | Members propose an **amendment**; it takes effect 48 hours later and the old version is kept. New rules can be added at once | A rule that can be edited in the moment it binds is not a rule. The research on commitment says it works when it is hard to undo. |
| Monitor assets and portfolio | Amounts the member types, updated at the **quarterly** review, shown against their own targets with an "as of" date. No prices, no gains or losses, no red or green | This is exactly what the workbook's portfolio tab does. Live prices would need paid data licences, would pull people toward checking, and would move you toward regulated territory. |
| Explore news for their assets and interests | A **monthly briefing**: at most five headlines with links, chosen by you, tagged by asset class or by a field the member picked. Each one names the bias it tends to pull. It ends | Free news feeds almost all forbid commercial use. News matched to what a person *holds* looks like personal advice. And a feed has no end, which is the opposite of what the course teaches. A short, finite, slightly old briefing is defensible on all three counts. |

## The rhythm

| How often | How long | What it is about | Money shown? |
|---|---|---|---|
| Weekly (member picks the day) | about 3 minutes | The steward, not the capital: state check, rule moments, decisions, process scores | No |
| Monthly | 20 minutes | Net worth log, the six dashboard numbers (typed from the workbook), the two monthly rules | Yes |
| Quarterly | 1 hour | Holdings amounts, allocation, drift against the member's own trigger | Yes |
| Annually | half a day | The written doctrine and charter | No |

A quiet week ("none of my rules had a moment") takes one minute, and that is a good week. There are no
streaks, points or badges, and no push notifications. The only reminders are about the member's own calendar.

## The five destinations

1. **Home**: what is due, the door to the Checkpoint, and the member's record in words ("9 of 9 rule
   moments followed this quarter", "3 urgencies expired on their own"). No dollar figures.
2. **Decisions**: the Checkpoint and the decision log.
   - *At the impulse* (ten seconds): name the decision, answer the state check, and a 48-hour clock starts.
   - *After the 48 hours*: the five anchors. The first one ("have 48 hours passed?") is answered by the
     clock, never by a button. The verdict follows from the answers.
   - *After 90 days*: score the process from 1 to 5. There is no field for gain or loss, on purpose.
3. **Rules**: the if-then rules with a count of how often each applied and was followed; amendments;
   guardrails; the doctrine as a read-only document.
4. **Portfolio**: typed amounts, three buckets, drift in points, "Inside" or "Past the trigger", each
   stamped with the review date it comes from. When a row is past the trigger, the screen quotes the
   member's own rebalancing rule back to them. It does not say what to do.
5. **Briefing**: the monthly issue. Two possible answers per headline: "Noted — no action" or "This pulls
   at me", which opens the Checkpoint.

The desktop version has the same five, plus a monthly review page designed for a desk.

## What stays in the workbook

The cash-flow plan, the debt map, the capital timeline and the compounding calculator stay in the
workbook. That is roughly 400 formulas you do not need to rebuild or debug. Once a month the member types
six results from the workbook's dashboard into the app. That is a deliberate cost: two minutes of typing a
month buys you weeks of build time.

There is no spreadsheet import in the beta. First-run setup is a guided copy-over ("bring your workbook"):
rules, guardrails, loudest bias, doctrine, allocation targets and review dates.

## Where I would push back on the original idea

1. **"Weekly portfolio monitoring" works against your own course.** Studies of investor behaviour mostly
   find that people who see returns more often take less risk and trade more, and regulators have found
   that app notifications raise trading. The evidence has gaps, so treat it as a sensible default rather
   than a law. The alternative is above: weekly is about behaviour, money keeps its monthly clock.
2. **"Web service and app service" at the same time doubles the work.** Build one responsive web app that
   installs to the phone's home screen. App stores add fees, review delays, a Mac for the iPhone build, and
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
   first thing built, and includes a tripwire with a no-code fallback.

## The assumptions that could sink it

| Assumption | How the plan tests it |
|---|---|
| Graduates will do a short weekly review | Paper test, four Sundays in January |
| They open the Checkpoint when a decision feels urgent | Pilot and beta: share of members who use it at least once in six weeks |
| They record "Not followed" honestly | Beta: share who record at least one |
| Their workbook is actually filled in | Ask in the paper-test invitation; setup is the first thing pilot members do |
| You can ship a private, working app in 12 weeks | Tripwire on Sun 24 Jan; cut order; never-cut list |
