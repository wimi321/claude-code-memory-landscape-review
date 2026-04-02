# Memory Landscape Review

[![Repo](https://img.shields.io/badge/github-memory-landscape-review-skill-181717?logo=github)](https://github.com/wimi321/memory-landscape-review-skill)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Collection](https://img.shields.io/badge/collection-claude--code--skills--extract-blue)](https://github.com/wimi321/claude-code-skills-extract)

Use when the user wants to review auto-memory, promote durable instructions into CLAUDE.md or local memory, and clean up duplicates or conflicts.

English | [简体中文](./README.zh-CN.md)

## Why This Skill Exists

Memory Landscape Review packages a reusable Claude Code workflow as a standalone public skill repository. It is designed for agent teams that want a well-documented, installable, and maintainable capability rather than an internal prompt fragment.

## Highlights

- Focused, reusable workflow with a clear trigger boundary
- Standalone skill root that works well in agent workspaces
- Agent metadata in `agents/openai.yaml`
- Public provenance back to the extracted Claude Code source
- Bilingual documentation for English and Chinese readers

## What It Is Good At

- Review and reorganize memory layers
- Running the workflow described in `SKILL.md` with explicit boundaries
- Producing repeatable outputs for operators and agent runtimes

## Example Requests

- Review my auto-memory and tell me what belongs in durable memory.
- Find duplicate or conflicting instructions across memory layers.

## Workflow

1. Gather repo memory files and current auto-memory context.
2. Classify each entry as repo-wide, personal, team-wide, or temporary.
3. Detect duplicates, conflicts, and outdated instructions.
4. Present a grouped report before making any changes.
5. Only apply promotions or cleanup after explicit approval.

## Inputs

- Repo memory files
- Auto-memory state
- User preference for shared vs local memory

## Outputs

- Promotion proposals
- Conflict cleanup report
- No-change recommendations

## Success Criteria

- Durable memory candidates are identified clearly.
- Duplicates and stale entries are surfaced.
- No edits happen before approval.

## Non-Goals

- Silently editing memory files
- Guessing personal vs shared intent when ambiguous

## Installation

### Use as a standalone skill

Clone this repository and place the repository root in a compatible skill directory.

### Use from a larger collection

This skill is also included in the parent collection:

- [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)

## Repository Layout

- `SKILL.md`: canonical skill instructions
- `README.md`: English project overview
- `README.zh-CN.md`: Simplified Chinese project overview
- `agents/openai.yaml`: UI-facing metadata for agent runtimes
- `references/`: provenance and support notes
- `LICENSE`: repository license

## Provenance

Derived from `src/skills/bundled/remember.ts`.

## Related Projects

- Parent collection: [claude-code-skills-extract](https://github.com/wimi321/claude-code-skills-extract)
- GitHub repository: [memory-landscape-review-skill](https://github.com/wimi321/memory-landscape-review-skill)
