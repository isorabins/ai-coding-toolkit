# AI coding toolkit

You decide what the software should do and what would convince you it works. The agent chooses how to build it.

## Install with Codex

For all 14 skills, use the [copy-and-paste installation prompt](INSTALL.md). It can personalize the two daily skills locally and works for first installs and updates. To try the instructions in a single project, start below.

## Try it in one project

Start with the default instructions. They work even if you never name a skill. Before substantial changes the agent should describe what you'll see, what must keep working, and a test that could expose a bad solution. If a product decision is missing, it should ask. Clear small fixes can go straight ahead.

| Tool | Default instructions at project root | Copy selected skill folders into |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | [AGENTS.md](templates/AGENTS.md) | `.agents/skills/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | [CLAUDE.md](templates/CLAUDE.md) | `.claude/skills/` |

Copy the matching template into a practice project. If the file already exists, merge the relevant paragraphs and preserve the project's rules. Copy whole skill folders, including references. Skip names you already have. Keep the [third-party notice](THIRD-PARTY-LICENSE.txt) with copied adaptations. Start a fresh session in the project.

Try this request without naming any skills.

> I want to stop duplicate contacts when I import my address book. Two different people named Lee have different phone numbers.

Watch for a question about how to identify duplicates. Once you've decided, ask how the agent will catch both a repeated import and the accidental loss of one Lee. Try the same file twice. Check the actual contacts and numbers, since a correct count can hide a missing person.

## End today and start tomorrow

Say “I'm done for the day” or use `$close-my-day`. The agent checks the projects you worked on, distinguishes verified results from unfinished work, and saves a restart prompt. If a useful lesson came up, it adds it to *Lessons from Working with AI*.

In a new session, say “Let's start my day” or use `$start-my-day`. The agent compares the last note with the actual project before recommending one first step. On a first run it starts from the current project.

Both skills use the same private local folder by default, `~/.local/state/ai-coding-toolkit/`. Daily entries live in `days/YYYY-MM-DD.md`, and lessons in `lessons.md`. Choose another private folder if needed and use it for both skills. Your assistant needs access to that folder. These routines run on request. They do not schedule work, commit your changes or publish notes.

## Pick only what helps

Use a dollar sign before a skill name in Codex and a slash in Claude Code.

| Skill | Example request |
| --- | --- |
| [behavior-governed-change](skills/behavior-governed-change/SKILL.md) | Show me what must survive a second import. |
| [wayfinder](skills/wayfinder/SKILL.md) | Map the decisions for supporting multiple sources. |
| [to-spec](skills/to-spec/SKILL.md) | Turn our agreement into a short local spec. |
| [to-tickets](skills/to-tickets/SKILL.md) | Break it into independently testable pieces. |
| [codex-goal-designer](skills/codex-goal-designer/SKILL.md) | Draft a Codex goal that preserves existing contacts. |
| [managed-autonomous-work](skills/managed-autonomous-work/SKILL.md) | Finish the agreed change locally and show the evidence. |
| [keep-it-small](skills/keep-it-small/SKILL.md) | Fix the import label only. |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md) | Find out why one Lee disappears. |
| [code-review](skills/code-review/SKILL.md) | Review my uncommitted changes against our original examples. |
| [human-app-testing](skills/human-app-testing/SKILL.md) | Repeat the import through the local UI and reopen the address book. |
| [understand-the-work](skills/understand-the-work/SKILL.md) | Show me where identity gets decided in the code. |
| [start-my-day](skills/start-my-day/SKILL.md) | Check where I left off and suggest one next move. |
| [close-my-day](skills/close-my-day/SKILL.md) | Save today's progress and one thing to remember next time. |
| [handoff](skills/handoff/SKILL.md) | Preserve our examples and the remaining checks for another session. |

Skills are instructions. They cannot grant permissions, add a browser or guarantee background execution. Review the diff and check the result yourself before release.

## Credits

The review, diagnosis, handoff, specification, ticket and Wayfinder skills are adaptations of [Matt Pocock's skills](https://github.com/mattpocock/skills). Their metadata identifies the source paths. The [MIT notice](THIRD-PARTY-LICENSE.txt) covers the upstream material.
