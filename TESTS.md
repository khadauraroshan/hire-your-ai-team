# Tests (0.1.0, December 9, 2026)

Two kinds of check: the files parse, and two dry runs on a made-up owner. The bakery, its owner and every customer below are invented for this test.

## 1. Files parse

- All 7 files in `agents/` and all 8 `skills/*/SKILL.md` files have YAML frontmatter that parses, with `name` matching the file or folder name and a `description`.
- `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` parse as JSON.
- Result, December 9, 2026: 15 of 15 frontmatter blocks parse as strict YAML, both JSON files parse. Pass.

## 1b. Clean-copy scan

The whole folder was searched for words that must never leave the author's own workspace (the author's product and tool names, private folders, private section names, banned buyer-copy words). Result: zero hits, except the author's name in LICENSE, CHANGELOG, the README's last line and the two `.claude-plugin` files. One false alarm (a three-letter word inside "gluten") was checked and is fine.

## 2. Dry run: the setup interview

Made-up owner: **Dana Ortiz**, who runs **Maple Street Bakery**, a one-oven bakery with a small shop and weekend orders.

| # | Question (short) | Dana's answer | Reflected back |
|---|---|---|---|
| 1 | You | "Dana Ortiz, she/her, owner and head baker." | "Dana, she/her, owner and head baker. Right?" Yes. |
| 2 | Business in one line | "Sourdough and pastries for my neighbourhood, plus custom cakes for birthdays." | Confirmed. |
| 3 | What you sell | "Loaves $9, pastry box $24, custom cakes from $65. Holiday pre-orders close Dec 18." | Confirmed. |
| 4 | Where the work happens | "Gmail, Square for payments, Instagram, Google Calendar. Orders come by email and DM." | Confirmed, names only. |
| 5 | Your voice | "Warm, a bit funny. 'Fresh out of the oven, come say hi.' Never say 'artisanal'." | Confirmed. |
| 6 | Needs your yes | "Any refund, any cake quote. Never mention my staff by name." | Confirmed. |
| 7 | Your day | "Board by 5am, I'm in the kitchen early. Quiet after 8pm. Invoices slip." | Confirmed. |
| 8 | What helps you | "A walk round the block. No faith stuff, plain is fine." | Confirmed: plain stillness. |

Checks: no password, key, card or account number asked for (pass). Every answer reflected back (pass). Faith left out because Dana said so (pass).

### The business.md it wrote

```markdown
# My business

## Me
- Name: Dana Ortiz
- Pronouns: she/her
- Role: Owner and head baker

## My business in one line
Sourdough and pastries for my neighbourhood, plus custom cakes for birthdays.

## What I sell
| Product or service | Price | Dates that matter |
|---|---|---|
| Sourdough loaf | $9 | none |
| Pastry box | $24 | none |
| Custom cake | from $65 | Holiday pre-orders close Fri Dec 18 |

## Where the work happens
- Email: Gmail
- Getting paid: Square
- Posting: Instagram
- Calendar: Google Calendar
- Customers: email and Instagram DMs

## My voice
- Lines that sound like me:
  > Fresh out of the oven, come say hi.
- Words I never want in my name: artisanal

## What always needs my yes
- Nothing is sent, posted, published, scheduled, paid, charged, refunded or deleted without my yes, for that one thing.
- Also: any refund, any cake quote
- Private, never touch or mention: staff names

## My day
- Board ready by: 5am
- Quiet hours: 8pm to 4am
- The thing that usually slips: invoices

## What helps me
- When the day gets heavy, this grounds me: a walk round the block
- Faith or tradition to include (optional): none, plain stillness please
```

Score against the skill's own list: 10/10.

## 3. Dry run: the Chief of Staff board

**What went in:** Dana's `business.md`; yesterday's board (Tue Dec 8) with three open items: a cake quote for a 40th birthday (since Dec 3), a flour supplier price rise (since Dec 7), and a café's unpaid invoice (since Dec 5); Dana's note today, "the café paid today"; the Executive Assistant's sort of 14 emails; the Bookkeeper's week total.

**What came out (`board.md`):**

```markdown
# Board: Wednesday, December 9, 2026

## Today's start

Feet on the floor, five slow breaths out, then the one thing below.

## Needs your yes

1. **A cake quote for a 40th birthday on Sat Dec 19** (since Dec 3) (due Fri Dec 11)
   - A customer asked by email for a two-tier lemon cake for 30 people.
   - Gmail, subject "40th birthday cake?", Thu Dec 3. The drafted quote ($140, from your custom cake price) is in chat from the Executive Assistant.
   - A yes means you send the draft yourself. Pre-orders close Dec 18, so this one fits.
2. **The flour supplier's price goes up 12% on Jan 1** (since Dec 7)
   - Their email says the 25 kg bag goes from $38 to $42.50.
   - Gmail, subject "Price update for 2027", Mon Dec 7.
   - The Board of Advisors can run "raise the loaf price or absorb it" through the four questions, if you want.
3. **Two holiday pre-orders asked about gluten-free options** (since Dec 9)
   - Your FAQ has no answer on gluten-free, so Customer Support drafted a holding reply and did not promise anything.
   - Instagram DMs, both from today. Drafts are in chat.
   - A yes means you add a gluten-free line to `faq.md` (or say "we don't offer it"), and the replies get finished from that.

## Your own to-do

- [ ] Send the café their next invoice for December's standing order, from Square (since Dec 9)

## The one thing that matters today

**The 40th birthday cake quote.** It's the oldest item, it's due Friday, and the order needs planning before pre-orders close.

## Coming up

| When | What |
|---|---|
| Fri Dec 11 | Cake quote reply due (yes-item 1) |
| Fri Dec 18 | Holiday pre-orders close |
| Sat Dec 19 | The 40th birthday cake, if the quote is accepted |
| Fri Jan 1 | Flour price rise starts (yes-item 2) |

## What each role did

| Role | Today |
|---|---|
| Chief of Staff | Board rebuilt. Ticked off: the café's unpaid invoice (since Dec 5), you said they paid today (Dec 9). |
| Executive Assistant | 14 emails sorted: 2 need you today, 3 this week, 4 to read, 5 to ignore. Cake quote drafted. |
| Head of Content | Nothing new today. |
| Bookkeeper | This week so far: $1,284 in sales, $412 in costs, $38 in fees. One question: is the $56 hardware store charge business or personal? |
| Customer Support | Two gluten-free questions, no FAQ answer, holding replies drafted (yes-item 3). |
| Wellbeing Mentor | Today's start written. |
| Board of Advisors | Ready for the flour price question, if you want it. |

## Ideas waiting

- A Saturday sourdough class for kids (since Dec 9)
```

**Checks against the `daily-board` skill:**

| Check | Result |
|---|---|
| One page, every heading from the template, in order | Pass |
| Every open item kept with its first since date (Dec 3 and Dec 7 unchanged) | Pass |
| Done item ticked off with proof, not asked again (café invoice) | Pass |
| Numbered yes-items, bold titles, "due" only where there's a real deadline | Pass |
| Every item says exactly where to look (app, subject, date) | Pass |
| No staff names (Dana's private rule) and no customer names | Pass |
| Nothing sent, posted or paid; the quote waits for Dana to send | Pass |
| No "artisanal" | Pass |
| One clear thing for today, with why | Pass |

Score against the skill's own list: 10/10.

## Not tested yet

- Live runs of the other five skills on real messages. These dry runs check the shape and the rules, not the quality of the drafts.
- Long sessions, where any AI can drift from its rules.
