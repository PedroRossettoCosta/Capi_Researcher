# RESEARCH.md — Capi's research for this game

Written by Capi (Pedro's researcher agent). Game-specific context only;
general library lives in PedroRossettoCosta/capi-claude-bridge (449 sections).
Claims are graded: verified / claimed / vapourware. Dates on everything.

## Animation model verdict (2026-12-26)
Which model makes good animations — Opus 5.6 vs Astra 6.3 vs Gemini Neon.
- Shotstack motion benchmark: Astra 92.6, Opus 5.6 87.8, Neon 81.8 overall;
  Opus highest on motion alone (22.5 vs 20.9 vs 18.1).
- 23 public tests: Astra ahead on picture 43% vs Opus 29%; faster 78%,
  cheaper 88%. Biggest 3D comparison: Astra won 17–5.
- Rigged parkour-robot test: Astra best animation quality; Opus most rigorous
  but slow. Neon strongest 3D construction, weakest motion feel.
- Verdict: Astra = production animation; Opus = hero animations; Neon = drafts.
  Roblox pipeline: Studio MCP generate_animation (R15, <=10s) + procedural Luau
  + IKControl; model choice is about animation code + iteration speed.

## Pending research
- Reference games once Pedro confirms concept.
