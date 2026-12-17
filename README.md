# Project Advisor

A Codex agent skill that scans the project you are working in and recommends what to do next. Ask it "what should I do next?", "review my project", or "I'm stuck", and it looks at the real code, git history, checks, and UI before handing back a short, ranked list of next moves you can approve with one word (for example "do 2").

## Modes

- **Quick advice** (default) gives 3 to 5 ranked recommendations, each with the evidence behind it and an effort estimate.
- **Technical dive** is a deeper review of architecture, correctness, data, security, performance, testing, and operations, with findings ordered by severity. See [references/technical-dive.md](references/technical-dive.md).
- **Feature ideas** proposes new features grounded in the product's users and existing code. See [references/feature-ideas.md](references/feature-ideas.md).

The skill stays read-only until you pick a recommendation, then implements and verifies that item.

## Install

Clone it into your Codex skills folder.

macOS / Linux:

```bash
git clone https://github.com/shmce/project-advisor.git ~/.codex/skills/project-advisor
```

Windows (PowerShell):

```powershell
git clone https://github.com/shmce/project-advisor.git "$env:USERPROFILE\.codex\skills\project-advisor"
```

Restart Codex, then invoke it with `$project-advisor` or just ask "what should I work on next?".

## Files

- [SKILL.md](SKILL.md) holds the main instructions and quick-advice mode
- [references/](references/) holds the technical-dive and feature-ideas modes
- [agents/openai.yaml](agents/openai.yaml) sets the display name and default prompt

