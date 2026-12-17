# Technical Dive

A slower, evidence-heavy review of how the project is built. The quick mode answers "what next?". This mode answers "how solid is this, and where will it hurt later?". Stay read-only until the user picks something to fix.

## Scope it first

Use the area the user named, or the item they asked to dig into. For a whole-project dive, map the project before judging it: main entry points, how requests or data flow from the UI to storage, the major modules and how they depend on each other, external services, and how it is built and deployed. For multi-repo projects, trace the contracts between repos (API shapes, shared types, environment variables).

## What to examine

Cover the areas that apply to this project and skip the ones that do not. Go to the code, configs, and command output for each.

- **Architecture**: module boundaries, duplicated logic, files or components that do too much, circular or tangled dependencies, places where one change forces edits in many files.
- **Correctness**: unhandled errors, missing input validation, race conditions, stale state, edge cases (empty, very large, offline, slow network), contracts between frontend and backend that have drifted.
- **Data**: schema and migrations, missing indexes or constraints, N+1 or full-table queries, data that can become inconsistent if an operation fails halfway.
- **Security**: auth and permission checks on every sensitive route, access rules (for example Supabase RLS), secrets in code or client bundles, injection risks, unsafe CORS or headers, dependency vulnerabilities (`npm audit` or the ecosystem equivalent).
- **Performance and cost**: heavy bundles, unnecessary re-renders or polling, slow endpoints, oversized payloads, anything that drives hosting or database bills.
- **Testing and tooling**: which critical flows have no tests, flaky or skipped tests, type-check and lint status, CI coverage of what actually ships.
- **Operations**: environment and config handling, logging and error visibility in production, deploy setup, how a failed deploy would be noticed and rolled back.

Run the project's own checks (build, type-check, lint, tests, audit) when they are safe and reasonably fast. Use measurements over guesses where you can, and say when a finding is an inference you could not confirm.

## Report format

The user prefers plain language even for technical material, so explain each technical term in a short phrase or everyday comparison the first time it appears.

1. **Snapshot**: a few sentences on how the project is put together, plus a small Mermaid diagram of the main parts when it helps.
2. **Health at a glance**: one line per examined area with a rating of solid, needs attention, or at risk.
3. **Findings**, ordered by severity (critical, high, medium, low). For each: what is wrong, where (clickable file link with line number), why it matters in practical terms (who is affected and how), the suggested fix, and the effort (quick, medium, large).
4. **Strengths** worth keeping, in one or two lines, so later changes do not undo them.
5. **Not checked**: anything you could not inspect or run, and why.

Keep the finding list focused. Group repeated instances of the same problem into one finding with a list of locations, and drop nitpicks that do not affect users, safety, cost, or future work.

Close by telling the user they can reply with finding numbers (for example "fix 1 and 3") to have you implement them. Then follow the same "After the user picks" guidance as quick mode.
