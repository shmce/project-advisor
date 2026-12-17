# Feature Ideas

Recommend new capabilities that would make the product more valuable to its users. Quick mode fixes and finishes what exists. This mode proposes what to build next. Stay read-only until the user picks a feature.

## Understand the product first

Work out, from the project itself:

- **Who uses it**: the user types or roles (for example customer, provider, admin), from routes, auth roles, database tables, and copy on the screens.
- **What it promises**: the core job it does for each user type, from the README, landing page, pitch or planning docs.
- **What exists today**: the main journeys each user type can complete end to end. Walk them in the running app when available, otherwise trace them through routes and components.
- **Where it is going**: roadmap notes, TODOs, issues, stated milestones (launch, demo, capstone defense, first paying users), and ideas the user already accepted or rejected in memory or docs.

If the user named a user type or area, focus there.

## Where good ideas come from

Look for features with evidence behind them:

- **Broken or dead-end journeys**: a user can start something they cannot finish (no way to cancel, edit, track status, get notified, recover an account).
- **Data already collected but unused**: tables or fields that could power history, search, filters, dashboards, recommendations, or reminders with little new backend work.
- **Half-built pieces**: stubbed routes, disabled buttons, unused components, or schema with no UI.
- **Expected basics for this kind of product**: things users of comparable apps assume exist (for example booking reminders, reviews, receipts, onboarding). Use web search to check comparable products when it would sharpen the idea, and say which ones you looked at.
- **Milestone needs**: what a demo, launch, investor, or grader would expect to see.

Skip ideas that do not fit the product's purpose or that only add novelty. Do not suggest rebuilding something that already works.

## Choose and rank

Give 3 to 5 features, ranked by user value relative to effort. Favor ideas that build on existing code and data. Include at most one ambitious idea, clearly labeled as such.

## Reply format

Plain language, bite-sized. Open with one or two sentences on who the product serves and the biggest gap you noticed. Then for each feature:

- **Feature**: name and a one-line description.
- **For whom**: the user type and the moment they would use it.
- **Why it matters**: the evidence (the dead-end screen, the unused table, the comparable product) and what it unlocks for users or the milestone.
- **How it would fit**: which existing files, tables, or screens it builds on, and what is new.
- **Effort**: quick, medium, or large.

Mark your top pick. Close by telling the user they can reply with a number (for example "build 2") or ask for more ideas for a specific user type.

## After the user picks

For a quick feature, build it directly. For a medium or large feature, first show a short plan (screens, data changes, steps) and build once the user approves it. Plan approval covers additive database changes listed in the plan. Replacing or loosening access rules (for example Supabase RLS policies) needs its own confirmation. Verify with the project's checks and in the browser at desktop and mobile widths, then report what changed and show the remaining ideas.
