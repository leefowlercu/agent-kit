# Socratic Tutor Plugin

Guides learners toward mastery through Socratic questions, skill tracking, and spaced review.

**Version**: 0.1.0
**License**: [MIT](LICENSE.md)

## Overview

Socratic Tutor starts with a diagnostic and builds a skill map for the topic. It asks one question at a time, revisits earlier material, and ends with a mixed assessment once you reach your target level.

## Installation

### Claude Code

With the Agent Kit marketplace added, run:

```text
/plugin install socratic-tutor@leefowlercu-agent-kit
```

### Codex

From the Agent Kit repository root, run `codex plugin marketplace add .`. Restart Codex and install **Socratic Tutor** from the **Lee Fowler Agent Kit** marketplace.

## Usage

Ask “Tutor me on SQL joins” to start a session. To invoke the skill directly, use `$socratic-tutor` in Codex or `/socratic-tutor:socratic-tutor` in Claude Code. During a session, ask to “show progress” or “save state” to get a block you can paste into a new session with “resume from:”.

## Included Components

| Component | Type | Description |
|-----------|------|-------------|
| [socratic-tutor](skills/socratic-tutor/SKILL.md) | Skill | Diagnostic placement, guided practice, spaced review, and assessment |

## Requirements

Claude Code or Codex. The skill has no additional dependencies.

## Documentation

The [bundled skill](skills/socratic-tutor/SKILL.md) comes from [Jane Street’s Agent Skills](https://github.com/janestreet/agent_skills/blob/45a7e47ad18b692e0df94df5619bc38b482f3d51/socratic-tutor/SKILL.md) and is included verbatim.
