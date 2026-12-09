<h1 align="center">Hire Your AI Team</h1>

<p align="center">
  <strong>Your business. Your life. Your team.</strong><br>
  Seven AI roles with plain job titles, clear rules and one daily one-page board, in one install. Free and open (MIT).
</p>

---

## Who it's for

Solo founders, creators and small business owners who run the whole business, and a life, mostly on their own. It's built to be gentle on busy and neurodivergent brains: one page a day, one thing at a time, nothing done behind your back.

## Your seven roles

| Role | What it does | Its skill |
|---|---|---|
| **Chief of Staff** | Builds your one-page daily board: numbered items waiting on your yes, each with a "since" date that never resets, then your to-dos, the one thing that matters today and what's coming up. | `daily-board` |
| **Executive Assistant** | Sorts your inbox into four piles and drafts replies in your voice. You press send. | `inbox-triage` |
| **Head of Content** | Turns one talk or voice note into a week of posts, in your words, with every added line marked. | `one-talk-week-of-posts` |
| **Bookkeeper** | Sorts your sales and costs from the files you share, counts each sale once, and lists what's unclear. Read only. | `sort-sales-and-costs` |
| **Customer Support** | Drafts kind replies from your own FAQ, and tells you when the FAQ has no answer. | `answer-from-faq` |
| **Wellbeing Mentor** | A gentle daily start and an overwhelm check: ground first, settle the body, then lighten the load. Faith optional, in your own tradition. | `daily-start-and-overwhelm-check` |
| **Board of Advisors** | Runs any decision through four questions: what's true, the opposite that's also true, why only those two, and what's underneath both. | `four-questions` |

Plus a first-run **`setup-interview`**: eight short questions that write your `business.md`, the one file every role reads.

The full team has many more roles.

## The rules every role keeps

- **Your yes comes first.** Nothing is sent, posted, published, scheduled, paid, charged, refunded or deleted without your yes in chat, for that one thing.
- **No passwords, ever.** No role asks for or handles a password, key, card or bank number. If a step needs a login, you do it.
- **Drafts, not decisions.** Every role hands you a draft or a recommendation. You decide.
- **Your business, your words.** Every role works from your `business.md` and keeps your voice. Nothing is made up.
- **Not advice.** The Bookkeeper never gives tax or investment advice. The Wellbeing Mentor shares lived-experience tools, never treatment.

## Install

**Claude Code (plugin, all seven roles and their skills):**

```bash
claude plugin marketplace add khadauraroshan/hire-your-ai-team && claude plugin install hire-your-ai-team@hire-your-ai-team
```

**Any agent that reads skills (Claude Code, Codex, Cursor and others):**

```bash
npx skills add khadauraroshan/hire-your-ai-team --all
```

Step by step, and how to add the roles by hand: [INSTALL.md](INSTALL.md).

## Your first five minutes

1. Open your business folder in Claude Code.
2. Say: **"Run the setup interview."** Answer eight questions, by typing or by voice.
3. Say: **"Build my board for today."** Your Chief of Staff writes `board.md`.
4. Any time after: "Sort my inbox", "Turn this talk into a week of posts", "How did the month look?", "Draft a reply to this customer", "I'm overwhelmed", "Should I do this or that?"

## What's in the box

```
agents/        seven role files (Claude Code subagents)
skills/        one skill per role, plus setup-interview
templates/     board.md and business.md
TESTS.md       dry runs on a made-up bakery owner
```

## Licence

MIT. Made by Khadaura Roshan.
