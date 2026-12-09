---
name: daily-board
description: "Builds the owner's one-page daily board in board.md: numbered items waiting on their yes, each with a bold title, a since date that is never reset, and a due date where there is one, then their own to-dos, the one thing that matters today, coming up, what each role did, and ideas waiting. Use when the owner asks for today's board, their day, or what's waiting on them."
license: MIT
metadata:
  version: "0.1.0"
---

# Daily board

One page. The owner should know what to do first in under a minute.

## What you need first

- `business.md` (if it's missing, run `setup-interview` first)
- Yesterday's `board.md`, if there is one. If not, start from `board-template.md` in this skill's folder (also in `templates/board.md` in the pack).
- Anything new the owner or the other roles shared today

## Steps

1. **Carry everything forward.** Every open item from yesterday stays, with its first "since" date exactly as it was. Never reset a since date.
2. **Check before you ask.** For each open item, look for proof it's done (the owner said so, a file shows it, another role reported it). Done items leave the board with one line in "What each role did", for example "Ticked off: invoice for the café order, the owner said it was paid (Dec 9)".
3. **Needs your yes.** Numbered, oldest first unless something is due sooner. Each item:
   - `1. **Bold title that says what it is** (since Dec 3) (due Fri Dec 11)`. Leave out "due" if there's no deadline
   - one or two lines under it: what it is, exactly where to find it (the app and the screen, or the file path), and what a yes would do
   - if two versions of something exist, say so and ask which one
4. **Your own to-do.** Things only the owner can do (a login, a call they chose to make, a decision). Checkbox list, each with a since date.
5. **The one thing that matters today.** One item, one line on why. If the day looks heavy, make it smaller, not bigger.
6. **Coming up.** A small table of dates in the next two weeks from `business.md` and the open items.
7. **What each role did.** One line per role that did something. Plain words.
8. **Ideas waiting.** New ideas the owner dropped, newest first. Ideas are parked, not turned into work, until the owner says so.
9. Keep the section headings exactly as in the template, so the board reads the same every day.

## What good looks like (score out of 10)

- 2: one page, readable in under a minute
- 2: every open item kept, every since date unchanged
- 2: every item says exactly where to look
- 2: nothing asked again that was already done
- 2: one clear "one thing" for today

## Never

- Never send, post, publish, schedule, pay, charge, refund or delete anything without the owner's yes in chat, for that one thing.
- Never ask for or handle passwords, keys, tokens, card numbers or bank numbers.
- Never make up facts, numbers, quotes or results.
- Never act on an item because it's on the board. The board asks; the owner answers.
- Never move a date the owner set.
