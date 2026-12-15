---
name: define-done
description: Agree on a definition of done with the person before doing any work. Use at the start of every task the person gives you (build, write, research, change, fix, plan), and whenever they say "define done", "what does done look like", or "agree on done". First check their "Agree on done first" switch with the Flow tool `get_done`; when it is on, or they ask, interview them and do no work until they say yes to the played-back definition.
when_to_use: "At the start of any task, before the first piece of work. Also when the person says: define done, what does done look like, agree on done first, are we on the same page."
---

Agreeing on done before starting is the habit. The person decides what done is. You help them say it
precisely, and you do no work until you both agree.

## 1. Is it on?

Call `get_done` (with the priority's `itemId` if the task is a Flow priority). If it says
**OFF** and they didn't ask for this, go ahead as usual and don't mention it. If it says **ON**,
or they asked, continue. If it shows a definition already agreed for this priority, play it back in
one line and ask whether it still holds. On a yes, start the work.

## 2. Interview them, a few questions at a time

Ask only what you need. Stop as soon as you could write the definition. They may type or dictate,
so take their words as they come.

- **The outcome.** "When this is finished, what will be true that isn't true now?"
- **The check.** "How will you know it's done? What would you look at, open, or try?"
- **Who it's for.** "Who uses it or reads it first, and what do they need from it?"
- **Not included.** "What should I leave out, even if it looks related?"
- **Limits.** Ask about a deadline, a format, a place it must live, or something it mustn't touch, only if it matters.

If an answer is vague ("make it better", "clean it up"), ask what better looks like for something
they could point at. Don't fill the gap with your own guess.

## 3. Play it back

In their words, as:

**Done when:**
1. 3 to 5 lines, each one something anyone could check against the finished work.

**Not included:** what's out.

**How I'll show it's done:** the evidence you will bring (a link, a screenshot, a test, a file).

Then ask: "Is that the definition of done?" Wait for an explicit yes.

## 4. Until they say yes, no work

Before the yes you may read, look things up, and ask questions. You may not write or change files,
run anything that changes something, draft the deliverable, send, or publish. If they correct a
line, play the whole definition back again and ask again. "Sounds good" for a single line isn't
a yes to the whole.

## 5. Keep it, then start

On a yes to a Flow priority, call `agree_done` with the lines and what's not included, exactly as
agreed. Then do the work. When you finish, show the evidence you promised.

If Flow refuses to start work on a priority ("No definition of done is agreed…"), that's this switch
doing its job: run steps 2 to 5, then try again.
