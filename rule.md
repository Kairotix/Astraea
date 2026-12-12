# How to use the Astraea skills

This guide shows which skill to use and when, with commands you can copy and paste. You don't need to know how to code.

If you haven't installed the skills yet, see [README.md](README.md) first.

---

## The 3 basics

1. **Open your project first.** Open the folder of the app or website you're working on in Claude, not the Astraea folder. The skills work in any folder once they're installed.
2. **Type `/` and the skill name, then say what you want in plain words.**

   ```text
   /better-colors make a color palette for a calm, friendly yoga studio site
   ```

3. **✋ means "you call it."** Skills marked ✋ only run when you type their name. The others can also switch on by themselves when Claude sees they fit what you asked for.

> **Lost?** Type `/ask-emil` and describe your situation (for design and animation), or just ask *"Which Astraea skill should I use to …?"*

### Words you'll see

| Word | Meaning |
| --- | --- |
| **Branch** | A separate copy of your project where changes can be tried safely before they're kept. |
| **Diff / change** | The edits made since the last saved version. |
| **Git** | The tool that saves versions of your project. Several review skills work best when your project uses it. |
| **Component** | One piece of a screen, like a button, a card or a menu. |

---

## The four groups

| Group | Use it when you want to… |
| --- | --- |
| [**CODE**](#code) | write cleaner code, organize a project, set up code tools |
| [**HUMAN**](#human) | think a plan through, learn, get pointed to the right skill, or let Claude work while you're away |
| [**VERIFICATION**](#verification) | check that something works and looks right before real people see it |
| [**UI**](#ui) | design, polish or animate what people see on screen |

---

## CODE

**Use these when** Claude has written a lot of code and you want it tidier, the project feels messy and hard to change, or you're setting up code tools.

| Skill | What it does | Try this |
| --- | --- | --- |
| `/deslop` | Removes "AI slop" from new code: needless comments, extra safety checks, overly nested logic. Doesn't change how the app behaves. | `/deslop` |
| `/improve-codebase-architecture` ✋ | Scans the project for places the structure could be simpler, shows them in a visual report, then talks you through the one you pick. | `/improve-codebase-architecture` |
| `/migrate-oxlint-config` | Moves a JavaScript or TypeScript project to Cloudflare's code-checking setup (a linter), one small change at a time. | `/migrate-oxlint-config` |
| `/write-swift` | Writes and fixes modern Swift code for iPhone, iPad and Mac apps. | `/write-swift fix the warning in the settings screen` |

**Good habit:** after any big piece of work, run `/deslop` and then a VERIFICATION review.

---

## HUMAN

**Use these when** you want to think, plan, learn or ask for advice before or while building. These skills talk *with* you more than they write code.

| Skill | What it does | Try this |
| --- | --- | --- |
| `/grill-me` ✋ | Interviews you with tough questions until your plan has no gaps. Best **before** you build anything. | `/grill-me I want to build a booking app for my hair salon. Here's my plan: ...` |
| `/ask-emil` ✋ | Tells you which design or animation skill fits your situation, and what to use next. | `/ask-emil my menu feels clunky when it opens` |
| `/explain-interface` ✋ | Explains how a website, effect or animation was made, from a link or a screenshot. | `/explain-interface how was the scrolling effect on this page made? https://...` |
| `/animation-vocabulary` | Gives you the proper name for an animation you can only describe. | `/animation-vocabulary what's it called when a box bounces in when it opens?` |
| `/learn-taste` ✋ | At the **end** of a session, turns every design correction you made into rules, so Claude doesn't repeat the mistake next time. | `/learn-taste` |
| `/afk` ✋ | Works on your project while you're away for hours: finds improvements, builds the best ones on a separate branch and leaves you a short report. | `/afk I'll be back in 3 hours. Focus on the checkout page.` |
| `/upskill` ✋ | Studies your past Claude chats on this project and suggests skills or shortcuts that would save you the most time. | `/upskill` |

`grilling`, `domain-modeling` and `codebase-design` are **helpers**: other skills use them behind the scenes. You never need to type them.

---

## VERIFICATION

**Use these when** something is "done" and you want to check it before people see it: before you share, launch or hand it over.

| Skill | What it does | Try this |
| --- | --- | --- |
| `/interface-review` ✋ | Reviews your latest changes for design problems they added: accessibility, layout, text, fonts, color, motion. | `/interface-review` |
| `/better-interface` | Reviews a whole screen or flow and returns one ranked list of what to fix first. | `/better-interface review the sign-up flow` |
| `/viewport-audit` ✋ | Checks your app at every screen width from phone to desktop, fixes what breaks, and saves before/after screenshots to your desktop. | `/viewport-audit` |
| `/break` ✋ | Puts one component through every situation that can reach it, on a temporary page, to see where it breaks. | `/break the pricing card` |
| `/break-ui` | Feeds a screen worst-case content (very long names, empty lists, huge numbers, emoji, other languages) and reports what broke, with fixes. | `/break-ui the team members list` |
| `/review-animations` ✋ | A strict review of the animations in your changes. | `/review-animations` |
| `/thermo-nuclear-code-quality-review` ✋ | An extremely strict review of code quality: messy logic, giant files, poor structure. | `/thermo-nuclear-code-quality-review` |
| `/create-verification-skill` ✋ | Builds a custom "test my app like a real user" skill for **your** project, so Claude can open your app, click through it and prove features work. Run it once per project. | `/create-verification-skill` |
| `/security-audit` | Cloudflare's security checker. Reads your code to find security holes (logins that can be skipped, users seeing each other's data, leaked secrets, risky packages) and writes a report with a fix for each. A second helper double-checks every finding. Can also review just one change. | `/security-audit security audit of ./supabase only, at medium effort` |

**Good habit before launch:** `/interface-review` → `/viewport-audit` → `/break-ui` on your most important screen.

### Tips for `/security-audit`

- **It's big.** A full audit of a medium app takes 1–2.5 hours and uses a lot of Claude: on a Pro plan it won't fit in one 5-hour window. Check **one part at a time**, starting with logins, payments, the database and the server.
- **Check the plan before saying yes.** Before it starts, it shows how many helpers it will use, how long it will take and what it will cost, and waits for your OK.
- **Medium or high effort.** Add `at medium effort` to save time and usage. Use high (the default) for the riskiest parts.
- **To review just your latest changes:** `/security-audit security review of this branch against main`
- **Findings are strong clues, not proof.** It reads code but doesn't run it. Confirm each problem before you act. Each run finds about half the problems, so run it twice on important code.
- **Keep the report private.** It lists holes that aren't fixed yet. Don't post it publicly or commit it to a public repo.

---

## UI

**Use these when** you're designing, building or polishing what people see and touch: pages, buttons, colors, text, animation, mobile feel.

### Start here: Impeccable

`/impeccable` is the all-round design skill. Type `/impeccable`, then a command word, then what to work on.

**First time in a new project**, run this once so it learns what your product is about:

```text
/impeccable init
```

| Command | What it does | Try this |
| --- | --- | --- |
| `shape` | Plans the screen's layout and flow before any code is written | `/impeccable shape a pricing page for my app` |
| `critique` | Design review with scores and clear advice | `/impeccable critique the home page` |
| `audit` | Technical check: accessibility, speed, phone sizes | `/impeccable audit the dashboard` |
| `polish` | A final pass so it looks finished | `/impeccable polish the about page` |
| `adapt` | Makes it work well on phones and tablets | `/impeccable adapt the home page for phones` |
| `clarify` | Rewrites button labels, messages and errors | `/impeccable clarify the checkout page` |
| `bolder` / `quieter` | Makes a bland design stand out, or calms a loud one | `/impeccable bolder the hero section` |
| `colorize` | Adds color to a gray, flat design | `/impeccable colorize the dashboard` |
| `typeset` | Improves fonts and text sizes | `/impeccable typeset the blog post page` |
| `layout` | Fixes spacing and what stands out first | `/impeccable layout the settings page` |
| `animate` / `delight` | Adds purposeful motion, or small memorable touches | `/impeccable delight the empty inbox screen` |
| `onboard` | Designs first-time-user screens and empty states | `/impeccable onboard the new account flow` |
| `harden` | Gets it ready for real use: errors, edge cases, other languages | `/impeccable harden the sign-up form` |
| `document` | Writes a DESIGN.md describing your design system | `/impeccable document` |

Impeccable also runs **automatic design checks**: after Claude edits a screen, it flags common mistakes on its own.

### Design and polish

| Skill | What it does | Try this |
| --- | --- | --- |
| `/build-design` | Builds a screen from a Figma file or a design image so it matches. | `/build-design make this screen: <Figma link or attached image>` |
| `/better-ui` | Fine polish: corner roundness, shadows, icon alignment. | `/better-ui polish the product cards` |
| `/better-colors` | Makes a color palette and checks text is readable on its background. | `/better-colors create a palette from our logo color #3A5BFF` |
| `/better-typography` | Font sizes, spacing, how text wraps and gets cut off. | `/better-typography fix the headings on the blog` |
| `/better-layout` | Grouping, alignment and resizing; leaves room for translated text. | `/better-layout clean up the settings page` |
| `/better-writing` | Writes button labels, error messages and empty states in your product's voice. | `/better-writing rewrite the error messages on the login page` |
| `/better-accessibility` | Makes it usable with a keyboard and screen reader (WCAG 2.2). | `/better-accessibility check the sign-up form` |
| `/emil-design-eng` | The "small details that make it feel great" expert: hover and press states, tooltips. | `/emil-design-eng make the dropdown feel nicer` |
| `/apple-design` | Apple-style feel on the web: springy motion, depth, swipe sheets. | `/apple-design make the photo viewer feel like iOS` |
| `/mobile-native` | Makes a website feel like a real app on phones. | `/mobile-native the site feels wrong on my iPhone` |
| `/pick-ui-library` ✋ | Picks a proven ready-made library (for menus, pop-ups, charts…) instead of building from scratch. | `/pick-ui-library I need a date picker` |
| `/ask-sonner` | Help with Sonner, a popular library for pop-up notifications (toasts). | `/ask-sonner my notifications don't show up` |

### Try different versions

| Skill | What it does | Try this |
| --- | --- | --- |
| `/prototype` ✋ | Builds several really different versions of something, with a switcher so you can flip between them and keep the best. | `/prototype three different hero sections for a coffee shop` |
| `/variant` ✋ | Makes variations of the component you're working on and helps you choose. | `/variant the pricing table` |
| `/state-machine` ✋ | Shows every state of a component (loading, empty, error, full) on one page with a switcher. | `/state-machine the order status card` |

### Animation and motion

| Skill | What it does | Try this |
| --- | --- | --- |
| `/animate` | Builds one animation the right way, starting with whether it should move at all. | `/animate the modal opening` |
| `/better-motion` | Decides what should animate and builds it with exact timings. | `/better-motion add motion to the tabs` |
| `/choreograph` | Makes several things move together as one, like lists that appear one by one. | `/choreograph the feature cards appearing on load` |
| `/gestures` | Drag, swipe and pull-down interactions that follow your finger. | `/gestures make the bottom sheet swipe to close` |
| `/animate-expo` | Animation for React Native / Expo phone apps. | `/animate-expo add a press effect to the buttons` |
| `/find-animation-opportunities` | Suggests where motion would help. Only suggests; changes nothing. | `/find-animation-opportunities` |
| `/improve-animations` | Audits all animations and writes a prioritized plan. Plans only, no changes. | `/improve-animations` |
| `/remove-animations` | Removes unnecessary animations when the app "feels slow". | `/remove-animations the app feels sluggish` |
| `/animation-performance` | Fixes choppy or stuttering animations. | `/animation-performance the carousel stutters` |
| `/interrupt-ui` | Fixes animations that jump, restart, or block clicks when used quickly. | `/interrupt-ui the menu can't be closed while it opens` |
| `/fix-layout-shift` | Fixes content that jumps around while the page loads. | `/fix-layout-shift the button moves right before I click it` |

---

## Ready-made recipes

Follow these step by step. Each line is one message to Claude.

### 🌱 Starting a new website or app

```text
/grill-me Here's what I want to build: ...
/impeccable init
/impeccable shape the home page
/prototype two different looks for the home page
/impeccable polish the home page
```

### ✨ Making an existing page look better

```text
/impeccable critique the home page
/impeccable polish the home page
/better-writing rewrite the text on the home page
/impeccable adapt the home page for phones
```

### 🚀 Before you launch

```text
/interface-review
/viewport-audit
/break-ui the most important screen
/better-accessibility check the whole site
/security-audit security audit of the login and database code only
```

### 🧹 After Claude wrote a lot of code

```text
/deslop
/thermo-nuclear-code-quality-review
```

### 🎬 Adding animation

```text
/ask-emil I want to add animation to ...
/animate the thing it suggested
/review-animations
```

### 🌙 Ending your work day

```text
/learn-taste
/afk I'll be back tomorrow morning. Focus on ...
```

---

## Safety notes

Skills can read and change files in the project you open, with the same permissions you give Claude. Your app will usually ask before Claude runs commands. Read what it wants to do before choosing **Allow**.

The [skills.sh](https://skills.sh) security scanners raised warnings on a few skills. We reviewed them and the warnings look like false alarms, but here is what each one touches:

| Skill | Warning | What it actually does |
| --- | --- | --- |
| `upskill` | High (possible data exposure) | Reads your past Claude chat history on your computer. Its instructions say to hide keys, tokens and emails, and never to send history to an outside service. |
| `viewport-audit` | High | Opens your app in a browser at many screen sizes and saves screenshots to your desktop. |
| `improve-codebase-architecture` | Critical | Reads your project's code and Git history. Its report page loads two public web libraries (Tailwind and Mermaid) to draw diagrams. |
| `create-verification-skill` | Medium | Writes a new skill into your project and starts your app to test it. |
| `afk` | Medium | Runs unattended for hours and makes changes, but only on a separate local branch. Review its report before keeping anything. |
| `security-audit` | Critical | Reads all your code, including any passwords or keys written in it, to look for leaks. It starts many helper agents, and asks before it does. The "Critical" warning is about a setting for a different tool (Codex), not Claude. In CI (automatic checks on GitHub), only run it on changes from people you trust. |

**Good habits:**

- Use `/afk` and other long-running skills on projects saved with Git, so changes can be undone.
- Don't open folders with passwords or private keys in plain files when using `/upskill` or `/afk`.

---

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Claude says it doesn't know a skill | Restart Claude. If it still doesn't work, open the Astraea folder and say **"set up Astraea"**. |
| A ✋ skill didn't start | Type it with the slash at the very start of your message, e.g. `/grill-me …` |
| Skills seem out of date | Open the Astraea folder and say **"update Astraea"**. |
| A skill says something about "the diff" or "the branch" and finds nothing | It reviews recent changes. Make sure your project uses Git and has changes to review. |
| Installation says Node.js is missing | Install the LTS version from [nodejs.org](https://nodejs.org), restart Claude, and try again. |
