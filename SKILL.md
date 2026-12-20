---
name: adversarial-feedback-annealing
description: Iteratively anneal a technical, product, or creative design by writing it to a file and running N (default 5) sequential fresh-context adversarial critic sessions (default Gemini Carbon High) prompted with "An expert in <domain> says this is not the perfect way to do this." Use whenever a design risks settling for convenient local workarounds instead of the genuinely optimal domain-native architecture.
---

# Adversarial Feedback Annealing

Stop shipping convenient band-aids when a deeper, domain-native architecture exists. This skill forces a design through **N sequential, fresh-context adversarial critique rounds** (default **5**), annealing from high-temperature first-principles demolition down to low-temperature convergence.

## When to Use

- Before committing compute, time, or engineering to a complex architecture or pipeline.
- Whenever you notice yourself reaching for quick procedural workarounds, stale model tiers, or proxy hacks that "pass unit tests" while missing true domain-expert quality.
- When the user asks to *anneal a design*, *red-team an architecture*, or *simulate expert adversarial feedback*.

## Protocol

### Step 0 — Freeze the Baseline in a Single File

Write the complete current design (intent, hard constraints, empirical failures so far, exact stage-by-stage architecture, model tiers, and known warts) into a single markdown file (`<design_path>`). Include an empty `## Annealing Log` section at the bottom.

Never anneal purely in chat memory — every round reads and rewrites the file on disk so improvements compound cleanly without context drift.

### Step 1 — Run N Sequential Fresh Critic Rounds (Default: N = 5)

Each round MUST be a **brand-new, fresh-context subagent** (never message or continue a previous round's critic — reusing context causes anchoring and politeness bias).

- **Default critic model:** `Gemini Carbon (High)` via `invoke_subagent` (using `TypeName: "research"` or `"self"` with read-only instructions so the critic critiques the file directly without mutating it).
- **Mandatory core framing:** Every round's prompt MUST lead with:
  > *"An expert in `<DOMAIN>` says this is not the perfect way to do this."*
- **Annealing Temperature Schedule (5 Rounds):**
  1. **Round 1 — First-Principles Demolition (High Temp):** Attack the core representation, pipeline topology, and model-vs-code boundary. Identify the single biggest architectural dead end that a top `<DOMAIN>` practitioner would laugh out of the room.
  2. **Round 2 — Craft & SOTA Parity (High-Mid Temp):** Attack the gap between "automated tests pass" and actual top-1% human/studio craft in `<DOMAIN>`. Hunt for hidden procedural proxies, wrong-domain tools (e.g., PBR tools forced onto NPR), and missing domain-native artifacts.
  3. **Round 3 — Hardest Out-of-Distribution Cases (Mid Temp):** Stress-test the revised architecture against the hardest, ugliest, most adversarial edge cases in the user's requirements. Find where the Round 2 design still collapses or degrades silently.
  4. **Round 4 — Compute, Data, Training & Economics (Low-Mid Temp):** Attack how compute, fine-tuning/adaptation, data curation, licensing, and model selection are actually executed. Call out under-used frontier models or wasted inference loops where targeted training wins outright.
  5. **Round 5 — Final Convergence, Simplification & Cut-List (Low Temp):** Cut residual complexity, over-engineering, and contradictory subsystems. Lock in a minimal, cohesive, high-leverage architecture with falsifiable go/no-go milestones.

### Critic Prompt Template

```text
An expert in <DOMAIN> says this is not the perfect way to do this.

Read <DESIGN_PATH> completely. This is Adversarial Annealing Round <K> of <N> (<ROUND_FOCUS>).

Rules for your critique:
1. Do NOT compliment the design, do NOT hedge, and do NOT suggest keeping bad legacy stages "as an optional fallback."
2. Think like a principal practitioner / technical director in <DOMAIN> who builds SOTA production systems and has zero patience for clever hacks that miss the craft bar.
3. Explicitly hunt for:
   - Procedural/scripted proxies pretending to do artistic or generative work
   - Wrong representations or mismatched tooling borrowed from adjacent domains
   - Stale model tiers or under-utilized compute
   - Hidden failure modes on the hardest target cases
4. Deliver:
   (a) The 3 deepest structural flaws in the current design (ranked by severity, citing exact sections).
   (b) The explicit KILL LIST — specific stages, scripts, or assumptions that must be deleted outright.
   (c) The concrete superior architecture that replaces them (exact representations, algorithms, models, data flow, and verification gates).
```

### Step 2 — Anneal the File Between Every Round

After each round returns, **immediately rewrite `<design_path>` in-place** before launching Round $k+1$:

1. **Actually delete what belongs on the kill list.** Never weaken a critique into *"keep both Approach X and Approach Y."* Commit to the stronger architecture.
2. **Preserve hard user constraints** (target domain, cast/edge cases, clean-room/legal bounds, hardware/budget reality) — reject any critic suggestion that violates a user constraint, and note why in the log.
3. **Append one concise entry to `## Annealing Log`:**
   - `### Round <K> — <Focus>`
   - **Flaws Killed:** 2–4 crisp bullets.
   - **Architectural Shift:** What changed in the core design.
   - **Rejected (if any):** Anything declined due to hard constraints.

### Step 3 — Deliver the Annealed Design

After Round $N$ completes and the final rewrite is saved:
- Present the **trajectory** (Round 0 → Round $N$ evolution table showing what died and what replaced it).
- Highlight the **final locked architecture** and the **immediate first executable step** that validates it.
- Link directly to the annealed design file.

## Anti-Patterns to Avoid

- **Parallelizing the rounds:** Rounds MUST be strictly sequential (`R1 -> rewrite -> R2 -> rewrite -> ... -> R5`). Parallel critics all attack the same Round 0 draft and fail to anneal.
- **Reusing the same critic session:** Always spawn a fresh subagent per round.
- **Cosmetic polishing:** If Round $k$ only renames stages or adds adjectives, you didn't apply enough adversarial heat. Demand structural replacements.
- **Kitchen-sink accumulation:** An annealed design should get **sharper and cleaner** by Round 5, not bloated with every idea from Rounds 1–4.
