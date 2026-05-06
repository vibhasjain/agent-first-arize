# proposal/agent-first/

Supporting artifacts for the agent-first Arize pitch (`../agent-first-deck.html`).

These four files are *mockups of what Arize should ship* if it commits to the agent-first thesis. They're written in the same shape an AI coding agent would actually consume them — flat, machine-readable, no marketing fluff, structured tables.

| file | what it is | where it would live |
|---|---|---|
| `mock-llms-full.txt` | Deep agent-readable reference covering pricing, instrumentation, CLI verbs, integrations | `arize.com/llms-full.txt` |
| `mock-comparison.md` | Honest side-by-side vs. Langfuse / Phoenix / Braintrust | `arize.com/comparison.md` |
| `mock-ax-init-output.txt` | The literal terminal output of `ax init --auto` running on my Closeout Copilot repo | What an agent sees during onboarding |
| `mock-watch-digest.md` | A realistic daily digest for the closeout-copilot project | What `ax watch` streams into a coding agent's chat |

## Why ship them as files

1. **The pitch is the artifact.** Anyone evaluating my take-home can read these as text rather than squinting at the deck mockup. The deck makes the point; the files prove the point can be cleanly authored today.
2. **They're agent-fetchable.** An agent could `curl` these via raw GitHub URL right now. That's the whole game — agent-readable docs and CLI output should be first-class.
3. **They constrain the design.** Writing the mock files surfaced specific decisions (pricing tiers, verb names, output formats) the deck only hand-waves at.

## How they map to the deck

- **Slide 5 (Discover)** — references both `mock-llms-full.txt` (the pitch for `arize.com/llms-full.txt`) and the parallel.ai HUMAN/MACHINE toggle pattern.
- **Slide 6 (Evaluate)** — references `mock-comparison.md` (the pitch for `arize.com/comparison.md`).
- **Slide 8 (Onboard)** — the right-pane terminal mock is a compressed version of `mock-ax-init-output.txt`. The full version is here.
- **Slide 9 (Operate)** — the right-pane chat mockup is a compressed version of `mock-watch-digest.md`. The full version is here.
