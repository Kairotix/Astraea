# Astraea

**A ready-made collection of Claude skills for building apps and websites.**

Astraea gathers 50 hand-picked skills from respected builders and designers into one place, so anyone on your team can set them up in a few minutes. You don't need to write code to use it.

---

## What is a "skill"?

A skill is a set of expert instructions that Claude can follow. Think of it as a recipe card: instead of explaining *how* to review a design or clean up code every time, you call the skill by name and Claude already knows the steps.

You use a skill by typing a slash `/` and its name in the Claude chat, followed by what you want in plain words:

```text
/impeccable critique the home page
```

Some skills also switch on by themselves when Claude sees they fit what you asked for.

## What is Astraea for?

Building a good app or website takes many kinds of know-how: clean code, good design, smooth animation, careful testing, and clear thinking before you start. Astraea brings skills for all of these together so you can:

- **Build better-looking screens** with design, color, typography and animation experts.
- **Keep code clean** by removing messy AI-written code and improving structure.
- **Catch problems before users do** with reviews, stress tests, security audits and phone-to-desktop checks.
- **Think more clearly** with skills that question your plan, explain things and point you to the right tool.

The skills are sorted into four groups. [rule.md](rule.md) explains each group, when to use it, and the easiest commands to start with.

| Group | In one line | Examples |
| --- | --- | --- |
| **CODE** | Write, clean and organize code | `/deslop`, `/improve-codebase-architecture` |
| **HUMAN** | Think, plan and learn alongside Claude | `/grill-me`, `/ask-emil`, `/afk` |
| **VERIFICATION** | Check and test work before it ships | `/interface-review`, `/security-audit`, `/break` |
| **UI** | Design and polish what people see | `/impeccable`, `/better-ui`, `/animate` |

## Get started

### What you need first

1. **Claude Code**: either the Claude desktop app (the *Code* tab) or Claude Code in a terminal.
2. **Node.js**: a free program the installer needs. Download the **LTS** version from [nodejs.org](https://nodejs.org) and install it with the default options. Restart Claude afterwards.
3. **A copy of this repo** on your computer. Use Git (`git clone <repo-url>`) or download it as a ZIP from GitHub and unzip it.

### Install everything (about 5 minutes)

1. Open the **Astraea** folder in Claude Code.
2. Type this in the chat:

   ```text
   Set up Astraea
   ```

3. Claude reads the instructions in [CLAUDE.md](CLAUDE.md) and installs every skill for you. Your app may ask before each step. Choose **Allow**.
4. When Claude says it's done, **restart Claude**.

The skills are installed for your whole computer, not only this folder. After setup you can open **any** app or website project in Claude and use them there.

> **Prefer to do it yourself?** The exact install commands are listed in [CLAUDE.md](CLAUDE.md) under "Install commands". Paste them one at a time into a terminal.

### Try your first skill

Open the folder of an app or website you're working on, then try one of these:

```text
/ask-emil I want to add a nice animation to my sign-up button
```

```text
/grill-me I'm planning a booking page for my salon. Here's the idea: ...
```

```text
/impeccable critique the home page
```

Not sure where to start? See [rule.md](rule.md).

## Keeping skills up to date

Skill authors improve their skills often. To get the latest versions, open this folder in Claude and type:

```text
Update Astraea
```

## What's inside

| Source | Skills | Made by |
| --- | --- | --- |
| [cursor/plugins](https://github.com/cursor/plugins) | deslop, thermo-nuclear-code-quality-review, create-verification-skill | Cursor |
| [cloudflare/oxlint-config](https://github.com/cloudflare/oxlint-config) | migrate-oxlint-config | Cloudflare |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | security-audit | Cloudflare |
| [mattpocock/skills](https://github.com/mattpocock/skills) | grill-me, improve-codebase-architecture, plus helpers: grilling, domain-modeling, codebase-design | Matt Pocock |
| [impeccable.style](https://impeccable.style) | impeccable (with 20+ design commands) | Impeccable |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | 17 skills: better-ui, better-colors, viewport-audit, afk and more | Jakub Krehel |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 22 skills: animate, gestures, break-ui, ask-emil and more | Emil Kowalski |

All credit goes to the original authors. Astraea only collects their skills and explains how to use them. Each skill keeps its own license.

## A note on safety

Skills run with the same permissions you give Claude, so they can read and change files in the project you open. A few skills got automatic warnings from the [skills.sh](https://skills.sh) security scanners. We reviewed them and the warnings look like false alarms, but you should know what they touch. See **Safety notes** in [rule.md](rule.md).

## Files in this repo

| File | What it's for |
| --- | --- |
| `README.md` | This page: what Astraea is and how to start |
| `CLAUDE.md` | Instructions Claude follows to install and update the skills for you |
| `rule.md` | The user guide: every skill, sorted by group, with easy commands |
