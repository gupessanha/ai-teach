# teach

A Claude Code skill for one-on-one tutoring. It measures where your understanding actually ends, plans a path from there to the topic you want, and walks it one reasoning step per message — writing the whole session to your Obsidian vault as it goes.

[Leia em português](README.pt-BR.md)

> **Language.** The skill files are written in Portuguese and it teaches in Portuguese by default. Set `IDIOMA` in `teach/config.md` to change the teaching language; the instruction files themselves stay in Portuguese.

## The idea

Asking a model to explain something gets you an explanation pitched at nobody in particular. It restates what you already know, skips the one step you needed, and reads like every other model output — which makes it hard to tell a solid claim from a fluent one.

This skill attacks all three. It measures before it teaches, it moves one step at a time, and it carries an explicit list of the stylistic tics that make model prose hard to trust.

## Two principles

**Optimal teaching depends entirely on this person's current understanding.** The ideal path minimizes both teaching what they already know and teaching what they cannot yet absorb. It runs exactly at the edge of their understanding — and you do not know where that edge is until you measure it.

**All of the learner's mental effort goes to the material.** Not less difficulty, but concentrated difficulty. Planning, finding sources, checking facts, ordering topics: the system absorbs those silently. A learner thinking about logistics is a system that failed.

## Three phases

**Probe.** Break the target topic into the dependency threads the lesson will actually use, then binary-search each thread for the edge with multiple-choice questions. No teaching during the probe, no commenting on answers, one question at a time — correcting mid-probe contaminates every measurement after it. Typically 8 to 25 questions. It ends when, for every thread, the last mastered concept and the first unmastered one can both be named.

**Plan.** Build a dependency graph from the measured edge to the goal: nodes are reasoning steps, edges are real dependencies. It goes in the log as a Mermaid diagram. The graph is not decoration — it is what forces the whole path to be reasoned through before the first word, instead of improvised step by step. A `teach-fact-checker` subagent verifies definitions, theorem hypotheses, and notation conventions in parallel while planning.

**Teach.** One reasoning step per message: exactly one new object, or exactly one new claim about an object already introduced. A quiz every one to three steps, testing application rather than recall. A wrong answer is not a cue to repeat the same explanation more slowly — it triggers a diagnostic question to find which sub-step broke, then a different route through the graph. Two failures at the same node by two different routes means the graph is wrong and a dependency below it was never measured.

## What is in here

```
teach/
├── SKILL.md              core: principles and the three phases
├── config.md             vault path, learner profile, tuning   <- edit first
├── references/
│   ├── style.md          the LLM-ism prohibitions              <- the heart
│   ├── probe.md          binary search for the edge
│   ├── plan.md           dependency graph
│   ├── teaching.md       one step at a time                    <- the opinion
│   └── log.md            Obsidian markdown format
├── agents/
│   ├── fact-checker.md   verification, no pedagogy
│   └── visualizer.md     SVG that renders and checks itself
└── commands/
    └── teach.md          the /teach slash command
```

`style.md` is the file that makes the difference in practice. It bans eighteen specific constructions — contrast by negation, reflex praise, announcing importance instead of delivering it, hype adjectives, minimizing difficulty with "just" or "simply" — each with what to do instead. It closes with the test that matters: would this message be identical for any other learner? If so, the probe was wasted.

`visualizer.md` is worth a look for a different reason. Writing SVG blind produces swapped axes and overlapping labels often enough that the subagent rasterizes its own figure, looks at the PNG, and fixes it before returning.

## Install

See [INSTALL.md](INSTALL.md) for macOS, Linux, and Windows.

Short version: copy `teach/` to `~/.claude/skills/`, copy the two agent files to `~/.claude/agents/` under the names `teach-fact-checker.md` and `teach-visualizer.md`, copy the slash command to `~/.claude/commands/`, then set your vault path in `config.md`.

## Requirements

- Claude Code, with the `AskUserQuestion` tool available. Without it, quizzes degrade to numbered text and nothing else in the protocol changes.
- An Obsidian vault, or any folder where markdown with LaTeX gets rendered. The log is written live during the session, not at the end.
- An SVG rasterizer, only if you want figures verified: `rsvg-convert`, Inkscape, or CairoSVG. Headless Chrome works as a fallback and needs no install.

## Usage

```
/teach differential forms
```

Or just say you want a solid introduction to something. The skill description fires on its own.

To resume, ask to continue: it reads the most recent log for the topic, runs a short retention probe over the nodes already covered, and picks up from where it stopped. A node that failed retention is retaught before moving on.

## Customizing

`references/teaching.md` is the file to edit. It holds the pedagogy — pace, quiz policy, what to do on a wrong answer, when a figure earns its place. Everything else is plumbing.

If the model starts sounding like a model again, `style.md` has usually fallen out of context in a long session. Either add an instruction at the end of `SKILL.md` to reread it every N steps, or move the five prohibitions you care about most into `SKILL.md` itself.

## Credits

The teaching system this skill implements comes from [**How I Use AI to Learn Things**](https://youtu.be/kzcI5F4tGiU) by [Eero Alvar](https://www.youtube.com/@EeroAlvar) — the two principles, the probe/plan/teach split, and the one-step-per-message rule are all his. This repository is a port of that system to Claude Code; the [differences section](INSTALL.md#diferenças-em-relação-ao-sistema-original) in INSTALL.md lists what changed along the way.

## License

[MIT](LICENSE).
