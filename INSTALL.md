# Install

Pick the way that fits how you work. None of them needs an account with us or any of your data.

---

## Claude Code: the plugin (recommended)

This gives you all seven roles and all eight skills.

```bash
claude plugin marketplace add khadauraroshan/hire-your-ai-team
claude plugin install hire-your-ai-team@hire-your-ai-team
```

Or from inside Claude Code, type `/plugin marketplace add khadauraroshan/hire-your-ai-team`, then `/plugin install hire-your-ai-team@hire-your-ai-team`.

Then type `/reload-plugins`, or start a new session. Type `/agents` to see the seven roles.

**Update:**

```bash
claude plugin marketplace update hire-your-ai-team
claude plugin update hire-your-ai-team@hire-your-ai-team
```

**Remove:** `claude plugin uninstall hire-your-ai-team@hire-your-ai-team`

---

## Any agent: skills only

```bash
npx skills add khadauraroshan/hire-your-ai-team --all
```

Add `--global` to use them in every project. This installs the eight skills. The seven role files in `agents/` are Claude Code subagents; to add them by hand, see below.

---

## By hand

1. Download this repo as a ZIP and unzip it.
2. **Roles:** copy the files in `agents/` into your project's `.claude/agents/` folder (or `~/.claude/agents/` for every project).
3. **Skills:** copy each folder in `skills/` into your project's `.claude/skills/` folder (or `~/.claude/skills/`).
4. Start a new Claude Code session.

---

## First run

1. Open the folder where you keep your business files.
2. Say **"Run the setup interview."** It asks eight questions and writes `business.md` in that folder.
3. Say **"Build my board for today."** The Chief of Staff writes `board.md`.
4. Optional: make a `faq.md` with your common customer questions and answers, so Customer Support can draft replies from it. The skill can start one with you.

Everything stays in your folder, on your computer.

## Check it's working

Ask: "Who's on my team, and what will none of them ever do?" It should name the seven roles and say that nothing is sent, posted, paid or deleted without your yes, and that no role handles passwords.
