---
name: priority-first-task-triage
description: Turn an overloaded task list into a realistic day plan by ranking tasks on deadline, impact, and effort, time-boxing the few that matter, and explicitly deferring, delegating, or dropping the rest. Use when asked to prioritize, plan the day, decide what to do first, or make sense of a long to-do list — triggers include "what should I do first", "plan my day", "prioritize these tasks", "I have too much to do", and "help me triage this list".
---

# Priority-First Task Triage

## Purpose

An overloaded list fails in a predictable way: everything looks urgent, so
the agent (or the human) starts with whatever is loudest, easiest, or most
recent — and the one task that actually mattered slips to tomorrow.

This skill inverts the order. Rank every task on deadline, impact, and
effort *before* scheduling anything, time-box only the few that fit the
real available hours, and say out loud what is being deferred, delegated,
or dropped. A plan that pretends everything fits is not a plan; it is a
wish list with times attached.

## When to Use

- Planning a day or week from a task list, inbox, or backlog.
- Deciding what to do first when several things compete.
- Re-planning after an interruption, a new urgent item, or a slipped task.
- Any request like "what should I do first", "plan my day", "prioritize
  these", or "I have too much to do".

## When NOT to Use

- The list has one obvious item — just do it; triage overhead is waste.
- Deadlines and priorities are already set by someone with authority
  (a sprint board, a duty roster). Follow that order; flag conflicts
  instead of re-ranking silently.
- The real problem is that a task is undefined or blocked, not that it is
  unranked. Clarify or unblock first, then triage.
- Long-horizon strategy (quarterly goals, career choices). This skill
  ranks executable tasks, not life direction.

## Workflow

### 1. Capture everything, then count the hours

List every candidate task in one place — including the ones hiding in
messages and memory. Then state the real capacity: available hours today
minus meetings, breaks, and a buffer of at least 20% for interruptions.
If capacity is unknown, ask once; do not plan against an imaginary
12-hour day.

### 2. Make each task executable

Rewrite vague items ("work on report", "deal with email") into a concrete
next action with a visible done state ("draft the results section",
"reply to the three flagged threads"). A task you cannot picture
finishing cannot be ranked or time-boxed honestly. Split anything longer
than about two hours into a first step that fits.

### 3. Rank on deadline, impact, and effort

For each task note three things:

- **Deadline** — hard (someone is waiting, a date is fixed) vs soft
  (self-imposed, movable).
- **Impact** — what changes if this is done today vs next week. Name the
  consequence, not just "important".
- **Effort** — a rough estimate in minutes, doubled if the task is
  unfamiliar or depends on someone else.

Sort by hard deadlines first, then by impact per hour. Quick wins
(under 15 minutes, real impact) may jump the queue only if they unblock
someone or clear a hard deadline — not merely because they are easy.

### 4. Time-box the few that fit

Pick tasks from the top until the boxes fill the capacity from step 1 —
usually one main task, two or three supporting ones. Give each a start
time or an order and a box length. Sequence demanding work into the
person's sharpest hours and admin into the troughs. Leave the buffer
unassigned on purpose.

### 5. Decide the rest explicitly

Every task that did not fit gets a named fate, never silent carry-over:

- **Defer** — to a specific day, with the reason it can wait.
- **Delegate** — to a named person, with the ask drafted.
- **Drop** — say plainly that it is not worth doing, and why.
- **Shrink** — do a smaller version that captures most of the impact.

Show this list to the user. The deferrals are where trust is won or lost:
hiding them makes tomorrow's list longer and today's plan dishonest.

### 6. Name the first action and the stop rule

End with exactly one first action ("open the draft and write the results
heading") and a stop rule for the main task ("stop at 11:30 whether or
not it is perfect; review then"). A plan without a starting move and a
stopping rule dissolves at the first distraction.

### 7. Re-triage, don't just append

When something urgent lands mid-day, re-run steps 3–5 with the remaining
hours. The new item displaces something by name; it does not stack on top
of a full plan. Say what moved and to when.

## Guardrails

- Never schedule more than the stated capacity. If the user insists
  everything is top priority, show the arithmetic and make them choose
  what leaves.
- Do not invent deadlines or consequences. If impact is unclear, mark it
  unknown and rank it below known-impact work.
- Estimates are guesses: label them, and prefer ranges ("45–90 min")
  over false precision.
- Protect recovery: breaks and an end time are part of the plan, not
  rewards for finishing early.
- A task deferred three times is a decision, not a delay — surface it
  for delegate/drop/shrink instead of deferring a fourth time.
- Keep the output scannable: today's boxes first, deferred list second,
  reasoning last and brief.

## Examples

### Good

> Capacity: ~5 focused hours (meetings until 11:00, buffer included).
>
> **Today, in order**
> 1. 11:00–12:30 — Draft results section (hard deadline: review at 15:00)
> 2. 13:00–13:45 — Reply to the three flagged client threads (unblocks two people)
> 3. 14:00–14:30 — Approve invoices (15 min each, due today)
>
> **Deferred explicitly:** slide redesign → Thursday (no deadline, low
> impact this week); inbox zero → dropped (the flagged threads are the
> real work). First action: open the draft, write the results heading.

Why it works: capacity is stated, boxes fit inside it, deferrals are
named with reasons, and there is one clear first move.

### Bad

> Here is your optimized schedule: 09:00 report, 10:00 email, 11:00
> slides, 12:00 invoices, 13:00 research, 14:00 planning, 15:00 review,
> 16:00 admin, 17:00 wrap-up. You can do it all if you stay focused!

Why it fails: nine tasks, no buffer, no ranking logic, nothing deferred —
the first interruption collapses the whole day, and the report that
mattered most got the same weight as admin.

## Quality Checklist

- [ ] Capacity stated in real hours, with meetings and buffer removed.
- [ ] Every task rewritten as a concrete next action with a done state.
- [ ] Each task ranked on deadline (hard/soft), impact, and effort.
- [ ] Time boxes fit inside capacity; buffer left unassigned.
- [ ] Every non-scheduled task has a named fate: defer, delegate, drop,
      or shrink — with a day, person, or reason.
- [ ] Exactly one first action and one stop rule named.
- [ ] No invented deadlines; estimates labeled as estimates.
- [ ] Output leads with today's plan, not with the reasoning.
