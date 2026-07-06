# Agent Rules

A reusable `AGENTS.md` rule set for keeping AI coding agents from guessing requirements, expanding scope, or hiding real failures behind silent fallback behavior.

## Purpose

This repository is for teams or individuals who want stricter AI agent behavior during software implementation.

The rules focus on four defaults:

- unclear requirements must be surfaced, not guessed
- product or business decisions must not be made silently
- fallback behavior must not be added without explicit authorization
- real failures must stay visible instead of being converted into fake success

## What This Covers

The included [`AGENTS.md`](./AGENTS.md) defines guidance for:

- requirement clarification
- ambiguity classification
- scope control
- unauthorized fallback prevention
- explicit failure semantics
- test behavior
- implementation-time uncertainty
- final response reporting

## Usage

To use these rules globally with Codex, copy `AGENTS.md` into your Codex home directory:

```bash
mkdir -p ~/.codex
cp AGENTS.md ~/.codex/AGENTS.md
```

To use them in a single repository, copy `AGENTS.md` into that repository root:

```bash
cp AGENTS.md /path/to/your/repo/AGENTS.md
```

Codex loads global instructions first, then project instructions. Project-level `AGENTS.md` files can override or extend the global rules.

## Core Principle

The agent must optimize for faithful execution, not creative completion.

Correct failure is better than fake success.

## Recommended Use

Use this as a base rule set, then add project-specific commands, conventions, and verification steps in your own repository-level `AGENTS.md`.

Keep the global rules focused on behavior you always want. Keep repo rules focused on the codebase.
