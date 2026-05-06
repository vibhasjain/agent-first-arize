# Agent-First Arize — pitch deck

A 14-slide split-screen interactive deck pitching **agent-first Arize**: the entire purchase, instrumentation, and operating loop should work without a human ever opening the UI. Humans become a review-and-override layer; agents become the default operator.

The one-liner: **UIs aren't dead. They come second.**

> Submitted as part of the Arize AI · AI Product Manager take-home.
> Author: [Vibhas Jain](https://vibhasjain.com) · 2026-05-02

---

## View it

- **Live:** *(Netlify URL once deployed — see below)*
- **Local:** open `index.html` in any browser. No build step.

## Navigate

- `→` / `Space` / click **next** — advance
- `←` — back
- `1`–`9` — jump to a slide
- click the dots in the footer — jump
- `#1`, `#2`, … — deep-link in the URL hash

Each slide's right-pane mockup auto-plays on entry and **resets** when you re-enter the slide.

## What's in the deck

| # | slide | right-pane animation |
|---|---|---|
| 1 | "I never opened the UI." | terminal: `ax watch` showing 47d uptime, never visited UI |
| 2 | Agents are the new user | morph: 2021 SaaS-icon-to-human → 2026 API-to-agent-to-human |
| 3 | The 7-step gauntlet | speed-run montage of yesterday's actual signup screenshots, t = 50:14 |
| 4 | The agent-first flow | 7 stages light up sequentially in pink |
| 5 | Discover — `arize.com/llms.txt` | parallel.ai-style HUMAN/MACHINE toggle clicks itself, page flips to markdown source |
| 6 | Evaluate — agent comparison | Claude Code chat builds a comparison table, recommends Arize at 92% confidence |
| 7 | Purchase — direct + marketplace | two terminals: `ax billing checkout` + Stripe `projects.dev` |
| 8 | Onboard — `ax init --auto` | terminal detects DSPy + LiteLLM in pyproject.toml, writes the file diff |
| 9 | Operate — digest in chat | three color-coded digest cards in Claude Code with quick actions |
| 10 | Self-improve — autonomous loop | trace fails → captured → variants → winner promoted, losers struck through |
| 11 | Report — humans review | mock weekly-digest email in light theme, sections fade in |
| 12 | Compound effect — TAM | SVG line chart, agent-first crosses human-first at y2 |
| 13 | MVP — 6 weeks | gantt with 4 shippable surfaces + ghosted Phase 2 |
| 14 | Closing callback | "I never opened the UI. / That's the product." with empty terminal |

## Supporting artifacts

`agent-first/` ships four mock files representing what Arize would publish if it commits to the agent-first thesis. They're written in the shape an AI coding agent would actually consume them — flat, machine-readable, structured tables.

- `mock-llms-full.txt` — what `arize.com/llms-full.txt` should serve (deep API reference + pricing + CLI verbs)
- `mock-comparison.md` — what `arize.com/comparison.md` should serve (honest side-by-side vs. Langfuse, Phoenix, Braintrust)
- `mock-ax-init-output.txt` — what `ax init --auto` should print when run on my Closeout Copilot repo
- `mock-watch-digest.md` — what `ax watch` should stream into a coding agent's chat as a daily digest

## Tech

Pure HTML + CSS + ~50 lines of vanilla JS. No build step. No external libraries except Google Fonts. Designed to deploy as a static site.

- Newsreader serif (editorial headlines) + Inter (body) + Geist Mono (code/terminal)
- Arize magenta `#ec4899` accent · dark mode default
- All animations are CSS keyframes triggered by an `.active.animate` class on each slide
- SVG chart on slide 12 uses `<animate>` with `begin="indefinite"` triggered via `beginElement()` on slide entry

## Deploy

```sh
netlify deploy --prod --dir=.
```

## License

Demonstration / pitch artifact. Not for redistribution.

---

**Built by [Vibhas Jain](https://vibhasjain.com)** · agent: Claude Code · Stack on display: Closeout Copilot at Hypertrack (DSPy ReAct + Claude + OpenAI + LiteLLM + Langfuse v3 in production)
