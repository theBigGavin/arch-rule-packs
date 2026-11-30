# arch-rule-packs

**An `AGENTS.md` that knows its rules can be wrong — every rule ships with the exact condition under which violating it is *correct*.**

Your AI coding agent (Claude Code, Codex, Cursor, any tool that reads `AGENTS.md` / `SKILL.md`) has probably been handed architecture rules before. Here is what usually goes wrong: the agent obeys them like a priest obeys dogma. It wraps a single Stripe client in an interface "because OCP", builds four layers for a 200-line service "because Clean Architecture", and invents a plugin system for a reuse that appears exactly once. The rules didn't fail. The **missing exit clause** failed.

This pack is different in one way and one way only:

> **Every one of the 21 rules ends with a `Violate when:` line.** No exceptions list is optional. A rule without an exit clause does not ship.

And every rule is enforced by nothing but text — no binary, no CI action, no runtime dependency. The agent reads it, applies it, and cites the rule (or its exit clause) in its own commit note.

## What you get

One file. `AGENTS.md`. ~800 tokens always-loaded. Drop it in your repo root:

```bash
curl -fsSL -o AGENTS.md https://raw.githubusercontent.com/theBigGavin/arch-rule-packs/main/AGENTS.md
```

Link it wherever your agents read rules:

```bash
ln -s ~/arch-rule-packs/AGENTS.md ~/.claude/rules/arch.md   # Claude Code
ln -s ~/arch-rule-packs/AGENTS.md ~/.codex/AGENTS.md        # Codex
ln -s ~/arch-rule-packs/AGENTS.md ~/.gemini/GEMINI.md       # Gemini CLI
```

## The pack (v0.1)

| # | Rule | Violate when |
|---|------|--------------|
| 1 | Source dependencies point inward (Dependency Rule) | a framework callback forces an outward edge — invert it with a port, don't just delete the import |
| 2 | Inner layers never name a vendor | the vendor's *protocol* is the business contract (e.g. HTTP status codes *are* the domain) |
| 3 | Business layer speaks in use-case names, not framework or model names | you are inside the composition root — the one file allowed to know `deepseek-v4-flash` |
| 4 | One fact, one owner; everything else is a derived view | the copy is a cache with a stated invalidation rule — then it is a view, not a second owner |
| 5 | Write the specific thing first; generalize only when duplication hurts | three real call sites already differ — then the abstraction earns its lines |
| 6 | No interface for a single client (YAGNI with a trigger) | the second client exists *today* in another repo you can point at |
| 7 | Frameworks are used, never obeyed; keep them at the rim | the framework's own extension model *is* your architecture (e.g. middleware chains) |
| 8 | A module answers to exactly one actor (SRP at component scale) | splitting would move one fact across two owners — merge back |
| ... | 13 more in `rules/` | each with its own exit clause |

Full text in [`rules/`](rules/). The counterweight rule — `21-speculative-abstraction.md` — *punishes over-design*: it fails an agent that adds an abstraction for a one-time client. That rule is the reason this pack exists.

## Does it work? (honest numbers, W1 target)

Bench: 10 small design tickets in a throwaway repo; a hidden check grades the *design*, not the tests. Same agent with and without the pack. Seed run (Python only):

| | without pack | with pack | over-design probe |
|--|--|--|--|
| design tickets passed | 3/10 | 8/10 | passes in both arms |

3→8, not 3→10 — the pack is a nudge, not a god-mode. The over-design probe (`speculative-abstraction`) is the guard: if a pack fixes architecture by creating ceremony, it is a bad pack. Full bench tasks and the hidden checks live in [`bench/`](bench/). Numbers are from *my* dogfood runs, model = the one I run daily; your mileage with a different model will differ. This repo does not claim the numbers generalize.

## Status

Open-source beta, free. A hosted version (pack + per-repo drift check) is in preparation — no "free forever" promise, and nobody who makes that promise has a business model yet.

## Relationship to other packs

- [`eugeneliukindev/seam-arch`](https://github.com/eugeneliukindev/seam-arch) — closest neighbour: same benchmark-driven spirit, single `AGENTS.md`. Difference: its rules are unconditional; ours ship an exit clause on every rule and grade over-design as a first-class failure.
- [`ciembor/agent-rules-books`](https://github.com/ciembor/agent-rules-books) — book-derivative rules at scale (3k★). Difference: summaries of what the author *said*; ours encode when *not* to apply what he said, distilled from running the rules through real multi-agent work.
- [`nathankim0/clean-architecture-skills`](https://github.com/nathankim0/clean-architecture-skills), [`archgate/cli`](https://github.com/archgate/cli) — skill/plugin and ADR-as-rules framings. Difference: zero tooling, zero enforcement runtime, explicit anti-dogma clauses.

## License

MIT. The exit clauses are the product; fork shamelessly, ship dogmatically.
