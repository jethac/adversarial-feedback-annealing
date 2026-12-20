# Adversarial Feedback Annealing Skill

An agent skill for iteratively annealing technical, product, or creative designs by writing the current design to disk and running **N (default 5) sequential, zero-memory fresh-context adversarial critic sessions** (default `Gemini Carbon High`) prompted with:

> *"An expert in `<domain>` says this is not the perfect way to do this."*

Built to stop agents from settling for convenient local workarounds that pass unit tests while missing domain-native SOTA craft.

## How It Works

1. **Freeze Round 0 on disk:** Write the full current design (constraints, empirical failures, stage-by-stage architecture, known warts) to a single markdown file.
2. **Run N sequential fresh critic rounds:** Each round spawns a brand-new, zero-memory critic session (never reusing prior critic context) along a simulated annealing temperature schedule:
   - **Round 1 (High Temp):** First-principles demolition of the core representation & model-vs-code boundary.
   - **Round 2 (High-Mid Temp):** Domain-native craft & SOTA parity audit.
   - **Round 3 (Mid Temp):** Hardest out-of-distribution edge cases & hidden failure modes.
   - **Round 4 (Low-Mid Temp):** Compute, data bootstrap, build-vs-train economics & closed-loop leverage.
   - **Round 5 (Low Temp):** Final convergence, contradiction audit, simplification cut-list & executable vertical slice.
3. **Rewrite & prune in-place between every round:** Delete everything on each round's kill list rather than hedging with "keep both as optional fallbacks," and log each structural shift in `## Annealing Log`.

## Installation

Copy `SKILL.md` into your agent's skills folder:

- **Antigravity / Gemini:** `~/.gemini/config/skills/adversarial-feedback-annealing/SKILL.md`
- **Claude Code:** `~/.claude/skills/adversarial-feedback-annealing/SKILL.md`

See [SKILL.md](SKILL.md) for the complete protocol, critic prompt template, and anti-patterns.

## License

MIT
