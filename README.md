# Tidy Code - Claude Code Skill

A comprehensive code tidying skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) based on Kent Beck's *Tidy First?* philosophy. It automatically applies 27 tidying rules when writing or modifying code.

## What it does

This skill teaches Claude Code to automatically tidy your code as it works — applying guard clauses, deleting dead code, extracting helpers, normalizing patterns, and more. It covers both practical code tidyings and the principles behind when and how much to tidy.

## Rules

### Code Tidyings (1-14)
1. **Guard Clauses** — Replace nested `if` blocks with early returns
2. **Delete Dead Code** — If it doesn't execute, delete it
3. **Normalize Symmetries** — Same pattern, same form everywhere
4. **New Interface, Old Implementation** — Wrap ugly APIs in clean ones
5. **Reading Order** — Arrange code for the reader, not the writer
6. **Move Declaration and Initialization Together** — No `let x` at the top, `x = ...` 30 lines later
7. **Explaining Variables** — Extract subexpressions into named variables
8. **Explaining Constants** — Replace magic numbers with named constants
9. **Explicit Parameters** — Make function inputs visible in the signature
10. **Chunk Statements** — Blank lines between logical blocks
11. **Extract Helper** — Pull out blocks with a clear purpose
12. **One Pile** — When bad decomposition hurts, inline and re-extract
13. **Explaining Comments** — Comment the *why*, not the *what*
14. **Delete Redundant Comments** — Remove comments that restate the code

### Managing Tidying (15-20)
15. **Separate Tidying** — Never mix structure and behavior changes
16. **Chaining** — How tidyings flow into further tidyings
17. **Batch Sizes** — Keep tidying batches small
18. **Rhythm** — Tidying is minutes, not hours
19. **Getting Untangled** — When tidyings and changes get mixed up
20. **First, After, Later, Never** — When to tidy

### Theory (21-27)
21. **Beneficially Relating Elements** — The definition of software design
22. **Structure and Behavior** — Why tidying creates value
23. **Time Value and Optionality** — The economics of tidying
24. **Reversible Structure Changes** — Tidy fast, it's easily undone
25. **Constantine's Equivalence** — cost(software) ≈ coupling
26. **Coupling vs Decoupling** — It's a trade-off
27. **Cohesion** — Coupled elements belong together

## Install

### Global (all projects)

```bash
curl -o ~/.claude/skills/tidy-code.md \
  https://raw.githubusercontent.com/AvraamMavridis/tidy-code-skill/main/tidy-code.md
```

### Per-project (team use)

```bash
mkdir -p .claude/skills
curl -o .claude/skills/tidy-code.md \
  https://raw.githubusercontent.com/AvraamMavridis/tidy-code-skill/main/tidy-code.md
```

Then commit `.claude/skills/tidy-code.md` to your repo. Everyone who clones gets the skill automatically.

### Manual

Download [`tidy-code.md`](./tidy-code.md) and place it in:
- `~/.claude/skills/` for global use
- `.claude/skills/` in any project for per-project use

## How it works

Once installed, Claude Code automatically applies these rules when writing or modifying code. No slash command needed — the rules are applied as part of normal code generation and editing.

## Inspiration

Based on Kent Beck's [*Tidy First?*](https://www.oreilly.com/library/view/tidy-first/9781098151232/) — a book about small, safe structural changes that make behavior changes easier.

## License

MIT
