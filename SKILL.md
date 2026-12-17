---
name: project-advisor
description: Proactively scan the current project and recommend what to work on next when the user has no specific request, such as "what should I do next?", "any recommendations?", "I'm stuck", "review my project", or "I don't know what to ask". Also runs a deeper technical dive (architecture, code quality, performance, security, testing) or recommends new features grounded in the product and its users when asked. Read-only until the user picks a recommendation.
---

# Project Advisor

The user is building something and wants you to take the lead on spotting what matters next. Look at the real project, form an opinion, and hand back a short, ranked menu of next moves they can approve with one word.

## Choose the mode

- **Quick advice** (default): the user wants to know what to do next. Follow the rest of this file.
- **Technical dive**: the user asks for a technical dive, deep dive, audit, architecture review, "how solid is this?", or wants to dig deeper into one recommendation. Read [references/technical-dive.md](references/technical-dive.md) and follow it. A dive can cover the whole project or a single area the user names (for example "deep dive on the backend" or "dive into 3").
- **Feature ideas**: the user asks for feature recommendations, "what should I add?", "what's missing?", or ideas for a specific user type or part of the product. Read [references/feature-ideas.md](references/feature-ideas.md) and follow it.

## Look before recommending

Ground every recommendation in something you actually saw. Skim what is cheap and revealing, adapting to the project type:

- What the project is: README, docs, package manifests, main entry points, folder layout.
- Where it is heading: recent git log, current branch, uncommitted changes, TODO/FIXME/HACK comments, open issues or PRs if a connector or `gh` is available.
- How healthy it is: whether it builds, type-checks, lints, and passes tests (run the project's own fast checks when they are safe and quick), outdated or vulnerable dependencies, secrets or config committed by mistake.
- How it feels to use: if there is a UI and a dev server or deployed URL is available, look at the main screens at desktop and mobile widths.
- Prior context: earlier decisions recorded in memory, AGENTS.md, or planning docs, so you do not re-suggest something the user already rejected or finished.

Stay read-only while advising. Do not edit files, install packages, commit, push, deploy, or message anyone until the user picks a recommendation.

## Choose what to recommend

Prefer a few sharp suggestions over a long audit. Rank by impact on the user's goal relative to effort, and favor:

1. Things that are broken or risky right now (failing build, crashing path, exposed secret, data-loss risk).
2. Half-finished work the user already started (dirty branch, TODOs, open PRs).
3. Gaps that block the project's obvious next milestone (launch, demo, submission, first users).
4. Improvements to the experience of the project's real users.
5. Developer-experience wins that make future work faster.

Skip generic advice that would fit any project ("add more tests", "improve docs") unless you can name the specific file, screen, or flow and say why it matters here.

## Reply format

Use plain language and keep it bite-sized. Open with one or two sentences on what the project is and where it seems to stand. Then give 3 to 5 numbered recommendations, each with:

- **What**: the change in one line.
- **Why it matters**: the concrete evidence you found (file, command output, screen) and who benefits.
- **Effort**: quick (under an hour), medium (one session), or large (several sessions).

Mark your single top pick. Close by telling the user they can reply with a number (for example "do 2") to have you implement it, ask for a technical dive on any item, or ask for a full technical dive or feature ideas for the project.

If you could not check something important (no dev server, tests too slow, no repo access), say so in one line so the user knows what the recommendations may be missing.

## After the user picks

Treat the chosen number as approval for that item's full scope. Implement it, verify it with the project's own checks (and in the browser for UI work), and report what changed. Then show the remaining recommendations again, updated if the change affected them.
