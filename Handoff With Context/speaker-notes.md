# Handoff With Context: Speaker Notes

**Duration:** About 5 minutes  
**Audience:** Software developers, QA engineers, product managers, and support teams  
**Slides:** 6

---

## Slide 1: Cover (~30 seconds)

Good morning everyone.

Most tickets do not fail while someone is writing the code. They stall during the gap between two people: when a developer moves a card to Ready for QA, when QA sends a bug back, or when support picks up a release note.

This short talk covers one small habit that takes about ninety seconds and removes most of the back-and-forth guessing when a ticket changes hands.

---

## Slide 2: Two versions of the same ticket (~60 seconds)

Look at the two strips on this slide. Both refer to the exact same ticket, TICK-482, moved to Ready for QA.

In the top version, the developer writes one line: "Fixed the discount bug. Deployed to staging." That feels fast in the moment. Yet the QA engineer now has at least three unanswered questions before testing can even start: which promo type was affected, whether existing invoices changed, and what to check first on staging.

In the bottom version, the same developer spends about a minute filling in four plain fields:

- **Changed:** Fixed percent promo rounding when cart total ends in .005; rounding now matches backend tax math.
- **Not covered:** Existing paid invoices were left untouched. Flat-amount coupons use a separate code path.
- **How to verify:** On staging, apply code SAVE15 to an order of $19.99 and confirm total shows $16.99.
- **Next owner:** QA verifies on staging, then moves to release if the rounding check passes.

QA can begin testing in ten seconds instead of waiting for a Slack reply.

---

## Slide 3: Why details vanish across hops (~55 seconds)

The diagram at the top is a simple illustration of what happens when context stays in chat or in memory. A ticket rarely stops at one handoff. It often moves from developer to QA, and then from QA to support or a product manager who has to answer customer questions.

If the handoff is just a status change, each person only catches part of the story. Three specific kinds of context disappear first:

1. **Assumptions made.** Things you verified quietly, like which environment flag was enabled or which test account you used.
2. **Edge cases skipped.** Paths you intentionally deferred so the fix stayed small. Without a note, QA reports them as regressions or support assumes they work.
3. **Trade-offs chosen.** Why you took option A instead of option B. Later readers otherwise wonder if the simpler approach was an oversight.

Two older studies help frame this. Patterson and colleagues (2004) observed handoffs in four high-consequence settings: NASA mission control, two Canadian nuclear plants, a US railroad dispatch center, and a Toronto ambulance dispatch center. Across those settings, 19 of 21 handoff strategies were used at least occasionally, including writing a summary before handoff and presenting updates in the same order every time.

Sutcliffe and colleagues (2004) interviewed hospital residents about 70 mishap incidents. Communication was one of the two most common contributing factors, and the authors noted that failures involved more than missing facts: unclear roles and conflicting expectations also caused trouble. That directly mirrors software handoffs where nobody states who owns the next step.

*Honest caveat:* both studies come from real-time high-stakes domains rather than software ticket boards. Treat the patterns as practical transfer ideas, not direct measurements of bug counts.

---

## Slide 4: What structured handoffs changed in hospitals (~60 seconds)

This dark slide highlights the strongest field test of structured handoffs in peer-reviewed literature: the I-PASS study published by Starmer and colleagues (2014) in the *New England Journal of Medicine*.

Nine pediatric hospitals standardized both written and spoken shift handoffs using a shared order of information, covering 10,740 patient admissions.

- Overall medical errors dropped **23%**, from 24.5 to 18.8 per 100 admissions (p < 0.001).
- Preventable adverse events dropped **30%**, from 4.7 to 3.3 per 100 admissions (p < 0.001).
- Nonpreventable adverse events did not change significantly (3.0 vs. 2.8, p = 0.79), which supports the idea that the change specifically reduced avoidable mistakes.
- Spoken handoff time stayed basically flat: **2.4 minutes** before vs. **2.5 minutes** after (p = 0.55). Adding structure did not slow the team down.

Now for the honest caveats. First, hospital shift changes carry life-or-death stakes that are much higher than a typical software ticket. Second, the study used a before-and-after bundle (training, mnemonic, and workflow changes together), so we cannot isolate one single bullet point as the cause. Third, six of the nine hospitals showed significant reductions; three did not. Still, the core lesson holds up well: a consistent, brief structure reduces preventable mistakes without eating up extra time.

---

## Slide 5: Four lines you can paste into any ticket (~55 seconds)

You do not need a heavy template or a 10-field form. On the left is a four-line structure you can drop right into any Jira, Linear, GitHub, or Trello comment:

1. `Changed:` what actually moved in the code or config.
2. `Not covered:` what you intentionally left out or did not retest.
3. `How to verify:` one concrete action and expected result.
4. `Next owner:` who picks this up next and what decision they should make.

A few practical guardrails keep this realistic:

- **Takes about 90 seconds** while the details are still fresh in your head.
- **Survives time zones and days off.** The next person can start without waiting for you to come back online.
- **Works when blocked too.** Write what you already tried and which specific answer unblocks you.
- **Skip it when it adds noise.** A one-line typo fix, obvious copy tweak, or solo task rarely needs four fields.

There is also a focus benefit to preventing unnecessary follow-up pings. In a controlled lab task requiring people to track their place in a sequence of steps, Altmann, Trafton, and Hambrick (2014) found that interruptions averaging just 2.8 seconds doubled sequence errors, and 4.4-second interruptions tripled them relative to baseline. Nonsequence errors were unaffected. That lab task is far simpler than writing code, so do not quote those exact multipliers as a bug-rate forecast. The takeaway is simpler: every avoidable "hey, quick question about this ticket" breaks the receiver's and sender's train of thought.

---

## Slide 6: Sources and closing (~40 seconds)

Before we wrap up, here is a quick prompt for the room: think of the last ticket you received that made you send a follow-up question. Which single line on the card would have saved that ping?

All four peer-reviewed papers referenced in this talk are listed above with direct DOI links so you can inspect the abstracts and methods yourself.

And the rule to keep in mind the next time you drag a card to the next column: a handoff is finished when the next person can start without chasing you.

---

## References

1. Patterson, E. S., Roth, E. M., Woods, D. D., Chow, R., & Gomes, J. O. (2004). Handoff strategies in settings with high consequences for failure: lessons for health care operations. *International Journal for Quality in Health Care*, 16(2), 125-132. https://doi.org/10.1093/intqhc/mzh026
2. Sutcliffe, K. M., Lewton, E., & Rosenthal, M. M. (2004). Communication failures: an insidious contributor to medical mishaps. *Academic Medicine*, 79(2), 186-194. https://doi.org/10.1097/00001888-200402000-00019
3. Starmer, A. J., Spector, N. D., Srivastava, R., et al. (2014). Changes in medical errors after implementation of a handoff program. *New England Journal of Medicine*, 371(19), 1803-1812. https://doi.org/10.1056/NEJMsa1405556
4. Altmann, E. M., Trafton, J. G., & Hambrick, D. Z. (2014). Momentary interruptions can derail the train of thought. *Journal of Experimental Psychology: General*, 143(1), 215-226. https://doi.org/10.1037/a0030986
