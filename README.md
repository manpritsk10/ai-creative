# Kalsify Creative

**Art direction, photography, storyboards and production**  
By Manprit Kalsi · Kalsify

One [Creative skill](.claude/skills/creative/SKILL.md) with 8 workflows for Claude Code and Codex. Start with a short brief or choose a workflow below.

## Quick start

Run in a terminal with Git and Claude Code installed and configured.

```sh
git clone https://github.com/manpritsk10/ai-creative.git
cd ai-creative
claude
```

Review the project before accepting workspace trust. Inside Claude Code, try this fictional example.

```text
/creative storyboard Plan a 15-second vertical product reveal with a 3-second opening, 8-second demonstration and 4-second end card. Leave room for a headline.
```

A valid timeline runs from 0–3, 3–11 and 11–15 seconds. Keep the final four seconds readable, preserve headline space across the crop and verify that the demonstration still makes sense on mute.

## Choose a workflow

| Command | Use it for | Example brief |
| --- | --- | --- |
| `/creative concept` | Creative territories | Develop launch concepts for an everyday object. |
| `/creative direction` | Art direction | Direct a desktop hero and its mobile version. |
| `/creative photo` | Photography plan | Plan a clean glass bottle shoot on a pale background. |
| `/creative image` | Image generation brief | Create a brief for a paper-and-ink editorial image. |
| `/creative storyboard` | Storyboard | Storyboard a 15-second product reveal. |
| `/creative shots` | Shoot schedule | Plan a half-day tabletop shoot. |
| `/creative motion` | Motion direction | Specify a gallery transition and reduced-motion treatment. |
| `/creative preflight` | Production checks | Review vertical and square cutdowns before delivery. |

## Codex

From the fresh clone's root on macOS or Linux, run the following with Codex installed. The copy stops if this skill already exists.

```sh
mkdir -p .agents/skills && mkdir .agents/skills/creative && cp .claude/skills/creative/SKILL.md .agents/skills/creative/ && codex
```

In Codex, use `$creative help` to see the menu. To use the skill in an existing project, copy the `creative` folder into that project's `.claude/skills/` or `.agents/skills/`. Refresh your copy when the source changes.

## Working with real projects

Identify the communication goal, viewer, format, duration, mandatory copy, approved assets, usage rights and production limits. Preserve product identity and marks. Translate references into original treatments using light, shape, scale and composition. State what was rendered and what remains a specification.

Use anonymised material. Keep briefs, customer data and credentials out of this public repository. External tools, live data and exports depend on the environment. The skill supplies instructions for an assistant and does not connect services on installation.

## Contribute

Fork this repository, clone your fork and create a branch. Edit `.claude/skills/creative/SKILL.md`. Run the example above and one case with missing information. Review your changes before committing.

```sh
git diff -- .claude/skills/creative/SKILL.md
git add .claude/skills/creative/SKILL.md
git commit -m "Improve Creative workflow"
git push -u origin HEAD
```

Open a pull request with the fictional input, expected result and what changed.

[Explore Kalsify Design](https://github.com/manpritsk10/ai-ux-design) · [Explore Kalsify Marketing](https://github.com/manpritsk10/ai-marketing)
