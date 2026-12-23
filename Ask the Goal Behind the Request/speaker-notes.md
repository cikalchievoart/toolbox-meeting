# Speaker Notes: Ask the Goal Behind the Request

## Slide 1: Ask the goal behind the request

Good morning everyone.

When another team sends a request in chat, it almost never arrives as an open problem. It usually arrives as a finished idea: add a button here, export this table, send an alert there.

This short talk is about pausing for one minute before starting work so we can hear the real goal underneath the phrasing.

---

## Slide 2: Two ways the same chat can go

Look at the two short chat threads side by side. Both start with the exact same message from operations: asking for a new CSV export button on the orders page.

In the first thread, the developer jumps straight into building what was asked for. Two days later, finance still has to delete columns and sum rows by hand every Monday morning.

In the second thread, the developer pauses to ask one plain question: what do you do with the file after downloading it? Turns out finance only needs one weekly total sent to a shared sheet. That takes twenty minutes with an existing report instead of two days building a new screen.

---

## Slide 3: What arrives in chat vs. what stays unsaid

A chat message usually shows only the top slice: the specific feature the requester imagined while rushing between meetings.

Right underneath that top slice sit the real constraints: who runs this step, how often it happens, what breaks when it is late, and whether waiting two weeks matters. And at the bottom sits the actual goal, such as sending one accurate number on Monday morning.

In design research, Kees Dorst and Nigel Cross watched nine experienced industrial designers work through an assignment. The stronger solutions did not come from accepting the initial brief unchanged. Designers reframed the problem and the solution together until both actually fit.

Source: Dorst, K., & Cross, N. (2001). *Design Studies*, 22(5), 425-437. https://doi.org/10.1016/S0142-694X(01)00009-6

---

## Slide 4: Why first ideas stick so hard

Two research findings explain why cross-team requests easily lock everyone onto the first proposal.

First, David Jansson and Steven Smith documented design fixation across four studies of engineering students and practitioners. When people saw a single example solution early, even a flawed one, they copied its features into their own concepts more often. Even explicit warnings not to copy those features often failed to break the habit.

Second, Kenneth Savitsky and colleagues studied the closeness-communication bias. In Experiment 1, listeners following ambiguous directions reached for an object only they could see more often with a friend (24% of trials) than with a stranger (15% of trials). In two follow-up experiments, speakers also overestimated how clearly friends and spouses understood them. Teammates who talk every day can fall into the exact same trap: assuming shared context without checking.

Honest caveat: Jansson and Smith tested physical engineering tasks, and Savitsky et al. tested friends and spouses in lab communication games, not software tickets. Still, the underlying human pattern shows up in everyday product discussions.

Sources:
- Jansson, D. G., & Smith, S. M. (1991). *Design Studies*, 12(1), 3-11. https://doi.org/10.1016/0142-694X(91)90003-F
- Savitsky, K., Keysar, B., Epley, N., Carter, T., & Swanson, A. (2011). *Journal of Experimental Social Psychology*, 47(1), 269-273. https://doi.org/10.1016/j.jesp.2010.09.005

---

## Slide 5: Three plain questions for cross-team chats

Asking about the goal does not need to feel like an interrogation. Here are three ordinary questions you can paste into chat or ask on a quick call:

1. "What happens right after you get this?" That surfaces the next human step or decision, where a simpler shortcut often hides.
2. "Who runs into this most, and how often?" That clarifies real scope before building automation for a once-a-quarter task.
3. "If we only solved the painful part today, what would that be?" That helps both teams separate the core fix from extra polish.

Many developers worry that asking follow-up questions sounds annoying or slow. Research suggests the opposite. Across controlled conversations and speed-dating field data, Karen Huang and colleagues found that people who asked more follow-up questions were seen as more responsive (listening, understanding, and caring) and were liked more. People also underestimated that positive effect before the conversation.

Honest caveat: those experiments studied get-to-know-you conversations and speed dating rather than workplace chat tools, so tone still matters. Keep questions short and curious rather than defensive.

Source: Huang, K., Yeomans, M., Brooks, A. W., Minson, J. A., & Gino, F. (2017). *Journal of Personality and Social Psychology*, 113(3), 430-452. https://doi.org/10.1037/pspi0000097

---

## Slide 6: When to ask first, and when to just build

This habit is not a reason to stall every ticket. Use judgment based on cost and clarity.

Ask first when the change takes more than a few hours, when urgency feels fuzzy, when someone asks for a manual workaround that keeps repeating, or when it is unclear who actually uses the result.

Just build it when it is a tiny typo or copy fix, an already-agreed bug report with clear reproduction steps, an active production outage needing a rollback, or a request where both teams already confirmed the goal earlier.

---

## Slide 7: Closing and sources

One curious question before coding often saves both teams a week of rework.

On the next unfamiliar request that lands in your chat today, ask what happens right after the requester gets it.

### Verified References

- Dorst, K., & Cross, N. (2001). Creativity in the design process: co-evolution of problem-solution. *Design Studies*, 22(5), 425-437. https://doi.org/10.1016/S0142-694X(01)00009-6
- Jansson, D. G., & Smith, S. M. (1991). Design fixation. *Design Studies*, 12(1), 3-11. https://doi.org/10.1016/0142-694X(91)90003-F
- Savitsky, K., Keysar, B., Epley, N., Carter, T., & Swanson, A. (2011). The closeness-communication bias: Increased egocentrism among friends versus strangers. *Journal of Experimental Social Psychology*, 47(1), 269-273. https://doi.org/10.1016/j.jesp.2010.09.005
- Huang, K., Yeomans, M., Brooks, A. W., Minson, J. A., & Gino, F. (2017). It doesn't hurt to ask: Question-asking increases liking. *Journal of Personality and Social Psychology*, 113(3), 430-452. https://doi.org/10.1037/pspi0000097
