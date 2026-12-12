# Astraea: instructions for Claude

Astraea is a collection of Claude skills for building apps and websites. This repo holds no app code: it holds the list of skills, the commands that install them, and a user guide (`rule.md`).

The people using this repo are often **not technical**. Talk to them in plain words, a few lines at a time. When you must use a technical term, explain it in brackets, e.g. "a terminal (the text window where commands run)".

## When to act

- **Setup**: on the first message of a session in this folder, check whether the skills are installed (see "Check what's installed"). If any are missing, or the person says "set up Astraea", "install the skills" or similar, run **Setup** below. Don't wait to be asked twice.
- **Update**: when the person says "update Astraea" or "update the skills", run **Update** below.
- **Questions**: when the person asks which skill to use, answer from `rule.md`, recommend **one** skill, and give them a command they can copy.

## Check what's installed

Skills are installed **globally** (for the whole computer, in `~/.claude/skills/`), so they work in every project, not just this folder.

Expected skill folders in `~/.claude/skills/` (50):

```text
deslop  thermo-nuclear-code-quality-review  create-verification-skill
migrate-oxlint-config  security-audit
grill-me  grilling  domain-modeling  codebase-design  improve-codebase-architecture
impeccable
afk  better-accessibility  better-colors  better-interface  better-layout  better-motion
better-typography  better-ui  better-writing  break  build-design  explain-interface
interface-review  state-machine  upskill  variant  viewport-audit
animate  animate-expo  animation-performance  animation-vocabulary  apple-design  ask-emil
ask-sonner  break-ui  choreograph  emil-design-eng  find-animation-opportunities
fix-layout-shift  gestures  improve-animations  interrupt-ui  learn-taste  mobile-native
pick-ui-library  prototype  remove-animations  review-animations  write-swift
```

List the folder and compare. Only run the install lines whose skills are missing.

## Setup

1. Say: *"I'll install the Astraea skills for you. It takes a few minutes. Your app may ask before each step, so please choose Allow."*
2. Check that Node.js is installed by running `npx --version`.
   - If it fails, say: *"The skills need Node.js, a free program your computer doesn't have yet. Download the LTS version from nodejs.org, install it, then restart this app and say 'set up Astraea' again."* Then stop.
3. Run each command under **Install commands**, one at a time, from any folder. Run them in the Bash tool (not PowerShell), so the `'*'` quoting works the same on Windows, macOS and Linux.
   - These commands download skills from GitHub. A security summary table is normal output. Don't stop for it, but mention any skill marked **High** or **Critical** in your final message.
   - If a command is blocked by the app's permissions, ask the person to allow it. Never use `sudo`, and never try to get around a block.
   - If a command fails for another reason, tell the person in plain words what failed, carry on with the rest, and list what failed at the end.
4. Check again with **Check what's installed**.
5. Finish with: *"All set. Restart Claude so it picks up the new skills. Then open any app or website folder and type `/ask-emil` or `/impeccable` to try them. The guide is in rule.md."* Mention anything that failed.

### Install commands

```bash
# 1. Cursor: code cleanup, strict code review, verification
npx -y skills add https://github.com/cursor/plugins --full-depth --skill deslop --skill thermo-nuclear-code-quality-review --skill create-verification-skill -g -a claude-code -y

# 2. Cloudflare: lint setup
npx -y skills add https://github.com/cloudflare/oxlint-config --full-depth --skill migrate-oxlint-config -g -a claude-code -y

# 3. Cloudflare: security audit of a codebase or of one change
npx -y skills add https://github.com/cloudflare/security-audit-skill --skill security-audit -g -a claude-code --copy -y

# 4. Matt Pocock: planning interviews and architecture (grilling, domain-modeling and codebase-design are helpers the other two need)
npx -y skills add https://github.com/mattpocock/skills --full-depth --skill grill-me --skill grilling --skill domain-modeling --skill codebase-design --skill improve-codebase-architecture -g -a claude-code -y

# 5. Jakub Krehel: interface design, reviews, audits (all skills)
npx -y skills add jakubkrehel/skills --skill '*' -g -a claude-code -y

# 6. Emil Kowalski: animation, motion, UI craft (all skills)
npx -y skills@latest add emilkowalski/skills --skill '*' -g -a claude-code -y

# 7. Impeccable: design skill plus its automatic design checks (hooks)
npx -y impeccable install --providers=claude --scope=global --yes
```

Notes:

- `--full-depth` is required for the Cursor, Cloudflare oxlint and Matt Pocock repos. Without it, some skills are not found. The security-audit repo doesn't need it.
- `-g` installs for the whole computer. `-a claude-code` installs for Claude Code only.
- Command 3 uses `--copy` because Cloudflare asks for a real copy of the skill, not a link to it, so the skill can't change in the middle of an audit.
- Command 7 also adds Impeccable's design checks (hooks) to the person's global Claude settings. Before running it, tell them: *"This last step also turns on Impeccable's design checks, which look over design changes and flag common mistakes."*
- In each new app or website folder, Impeccable works best after `/impeccable init`, which saves what the product is about. The person runs that in their app folder, not in this one.

## Update

Run these, then tell the person to restart Claude:

```bash
npx -y skills update -g -y
npx -y impeccable install --providers=claude --scope=global --yes --force
```

## Rules for this repo

- **Don't install skills into this folder** (no project-level `.claude/skills/`). Everything is global. A second copy here would show every skill twice.
- **Adding a skill to Astraea**: add its install command above, its folder name to the expected list, a row in `README.md` ("What's inside"), and an entry in `rule.md` under the right group (CODE, HUMAN, VERIFICATION or UI). Keep the counts in all three files in sync.
- **Removing a skill**: do the reverse, and remove it from the person's machine with `npx -y skills remove <name> -g -y` only if they ask.
- Write every doc for non-technical readers: short sentences, plain words, an example command for everything.
