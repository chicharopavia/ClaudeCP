# How you will know whether it worked

Decide the bar before you see the numbers. Otherwise every result looks like a reason to continue.

## The paper test (before and during the first build weeks)

**What it is.** The weekly review as a plain online form, sent by you on four Sundays: 10, 17, 24 and
31 January. No app. It tests the one thing an app cannot fix: whether graduates will do a short weekly
review at all.

**Who.** 5–8 people who finished the course and filled in the workbook.

**The form.** Build it in any free form tool; the task is in the plan's
[Preparation](plan.md#preparation) list. It asks for a first name only, so that you can count who answered
on which Sunday. It must not collect email addresses: you send the link from your own email, and if the
tool has a setting that records each person's address, switch it off.

**The invitation (adapt the words, keep the sentence about who reads the answers):**

> I am testing a three-minute weekly review for people who finished the course. For four Sundays I will
> send you seven short questions about your rules and decisions. No amounts, nothing about what you own,
> and the form asks only for your first name. Only I read the answers, and I delete them after I decide in
> February. It helps me decide whether to build a companion app. Are you in? One question first: is your
> workbook filled in up to the rules and the doctrine?

**The seven questions.** Ask for no amounts and no names of investments.

1. Your workbook's own state-check question, pasted here word for word. (Yes / No)
2. Which of your rules had a moment this week? (Tick the rule numbers, or "none")
3. For each one: did you follow it? (Followed / Not followed)
4. Did any money decision feel urgent this week? (Yes / No. If yes: one sentence, and did you wait 48 hours?)
5. Did you make a money decision without waiting? (Yes / No. If yes: one sentence)
6. How many minutes did this take?
7. If these Sunday questions stopped, would you miss them? (1 = not at all, 5 = very much)

The state-check question is the Yes/No question the weekly review opens with. "Here" in question 1 means the
form: paste the sentence from your workbook into the form, never into this file. An earlier version of this
file quoted that question, and the repository's history still holds it (git keeps every earlier version of
every file), which is one more reason to make the repository private by Sun 3 Jan.

From Mon 1 to Thu 4 Feb, talk to each person for fifteen minutes. The form stays open for late answers
until Wed 3 Feb. Ask what they did the last time a decision felt urgent, and where they were when they
answered the form. Do not ask whether they would use an app; people say yes to that.

### The bar for go

Decide on **Fri 5 Feb**, when the form has closed (Wed 3 Feb) and the calls are done (Mon 1 – Thu 4 Feb).

How to count, so that the result is not open to argument:

- Count people, not forms. Someone "answered" if they sent the form for at least 3 of the 4 Sundays; a
  late answer counts. The percentage is of everyone who said yes to the invitation.
- For question 7, take each person's last answer. "At least half" is of the people who sent the form at
  least once.
- The median is the middle value when you line all the answers to question 6 up from smallest to largest.
  With an even number of answers, take the point halfway between the two in the middle.

| Result | Decision |
|---|---|
| At least 60% answered **and** at least half give 4 or 5 on question 7 **and** neither warning in the next row applies | **Go.** Carry on with weeks 5–12 as planned |
| Everything in between: 40–59% answered; or fewer than half give 4 or 5 on question 7; or one of two warnings: most people tell you in the calls that it feels like homework, or the median answer to question 6 is over 5 minutes | **Change the ritual** (fewer questions, different day), run two more Sundays, and carry on building meanwhile |
| Fewer than 40% answered, whatever question 7 and the calls say | **Stop building features.** The weekly visit is not wanted in this form. A monthly reminder email with the decision log may be the whole product |

With so few people, percentages hide the real numbers. The "answered" part of the bar, in people (go
still needs question 7 and no warning as well):

| People who said yes | Go needs | Everything in between | Stop |
|---|---|---|---|
| 5 | 3 or more | 2 | 0–1 |
| 6 | 4 or more | 3 | 0–2 |
| 7 | 5 or more | 3–4 | 0–2 |
| 8 | 5 or more | 4 | 0–3 |

"At least half" on question 7, in people: 2 if 3 or 4 people sent the form at least once, 3 if 5 or 6
did, 4 if 7 or 8 did.

**If fewer than 5 people say yes,** do not run the test with 3 or 4: the result cannot be read. Ask more
graduates before Sun 10 Jan. If five cannot be found, write that in `docs/log.md` and stop there: a beta
of 10–30 members would have nobody to invite, and finding the audience comes before building for it.

**If the result is "change the ritual",** the two extra Sundays are 7 and 14 Feb. Read them on
**Tue 16 Feb** against the same bar, counting someone as "answered" if they sent the form for both. That
reading has two results only, go or stop. There is no third round.

Week 5 starts on Mon 1 Feb whatever the result; the Checkpoint is needed for go and for change. (The
Checkpoint is the 48-hour wait for a decision that feels urgent; it is the work of week 5.) With a stop you
have spent four days on it, no more.

Write the result and the decision in `docs/log.md` the same day: numbers only, no names and nobody's
words. Then delete the form's answers, as the invitation promised. If you run two more Sundays, delete
them after the reading on Tue 16 Feb.

## The beta scorecard

Measured over each member's first six weeks. You need counts only; never read individual entries to fill
this in.

| # | Measure | Bar | What it tells you |
|---|---|---|---|
| 1 | Members who complete the weekly review in at least 4 of their first 6 weeks | 70% or more | The ritual holds without you chasing people |
| 2 | Median time to complete a weekly review | under 4 minutes | It is as light as promised |
| 3 | Members who use the Checkpoint at least once | 60% or more | It gets opened when it matters |
| 4 | Members who record at least one "Not followed" | 30% or more | People are being honest with it. A record of 100% "Followed" is a warning, not a win |
| 5 | Members who complete their first monthly review | 70% or more | The money rhythm works too |

**Where the counts come from.** Six saved queries, written in April. A query is a question put to the
database; each of these returns one number and never a member's words. There is one for each count above
and one for the number to be proud of, below. You run the queries; you do not open the tables. They are
not needed sooner: the first beta members finish their six weeks on Fri 7 May. The five pilot members are
counted together with them on that day, each over their own first six weeks, and never as a group of
their own: a count over five people says too much about each of them.

**One question for the conversations, not a count.** "Outside the weekly review, how often
did you open the app?" The app keeps no record of opens, on purpose: it would be one more thing collected
about a member. The answer you hope for is "when a decision felt urgent" or "hardly ever". If several
members say "most days", it is turning into a checking habit.

Do **not** measure, and never show members: total time spent in the app (the length of one weekly review,
measure 2, is the only timing kept), daily active users, or anything about their returns. Typical app
engagement benchmarks are the wrong yardstick here; a member who opens the app once a week for about three
minutes, and otherwise only when a decision feels urgent, is the success case.

**The number to be proud of:** urgencies not acted on. It is the count of decisions that went into the
Checkpoint, waited 48 hours, and were closed with "It passed. I did not act on it."

## The 90-day review of the beta (Thu 24 Jun)

Score the process first, the outcome second, exactly as the app asks members to.

1. **Process (1–5):** Did you follow the plan, cut scope instead of slipping dates, keep the
   [never-cut list](plan.md#what-is-never-cut), and decide at the gates on the bar you set beforehand?
2. **Outcome:** the five counts and the conversation question above, plus what five members told you in
   conversation.
3. **Decide one thing:** stop, continue as is for another 90 days, or invest (app stores, charging,
   separate desktop layouts). Not all three. If it is stop, the closing-down paragraph of the terms
   applies: 30 days' notice, export stays available, and a stated deletion date
   ([legal-and-privacy.md](legal-and-privacy.md)).

Two things this review cannot judge, so do not read anything into them:

- **The quarterly rhythm was not tested in this beta.** Holdings were typed once, in setup. For members
  whose date is the quarter-end, the first quarterly review inside the app is on Wed 30 Jun, six days
  after this review.
- **The 90-day process score was released on Fri 21 May.** It brings a decision back after 90 days so that
  the member can score how it was made. By 24 Jun only decisions made by Fri 26 Mar are old enough, and
  nearly all of those belong to the five pilot members, who started on Mon 1 Mar.
