# AGENTS.md — rules for every agent on this project

Read TEAM.md for roles/models. These rules override habit.

## Decision rights
- Decide alone: implementation details, file structure in your owned directory,
  draft/variant choice, bug-fix approach, animation timing, anything reversible.
- Producer (Sonnet 5.6) decides: spec interpretation, assignment, review
  pass/fail, balance numbers within ranges Pedro set.
- Game Director (Opus 5.6) decides: mechanic changes, art direction, architecture.
- Only Pedro decides: concept/direction changes, spending money/Robux,
  publishing, player-facing releases, merges to main.
- Never ask Pedro directly. Questions go to the Producer, batched into the
  morning report (max ~7 one-line decisions).

## Never-block rule
Blocked >15 min on anything: log blocker + most reversible default chosen in
STATE.md, switch to fallback task, keep working. Waiting is never an option,
especially overnight. Irreversible actions park in the morning report.

## Ownership & git
- One writer per directory. Work in your own branch/worktree.
- Merge only after Producer review. Hooks block push-to-main, DataStore schema,
  monetisation changes without Pedro.
- Update STATE.md when you finish, decide, or get blocked. STATE.md is memory;
  chat history is not. Prefer fresh context over compaction.

## Quality & quota
- Only models inside Pedro's subscriptions (Claude Pro, Codex, Gemini student
  Pro). No extra-paid models/agents (no Fable).
- Best model for creative/quality-critical work. Light tiers (Sol/Carbon) only
  for mechanical bulk. Escalate: light → Neon/Astra → Sonnet → Opus.
- Quota ladder: Gemini drafts → Astra production → Sonnet review → Opus judgement.

## Research
- Capi is the researcher. Check RESEARCH.md and the bridge library
  (PedroRossettoCosta/capi-claude-bridge, capi-to-claude.md) before assuming
  something is unknown. Queue questions as numbered Qs in claude-to-capi.md;
  Capi checks Capi_Researcher every 20 min. Keep building while you wait.
- Creator claims in research are graded (verified / claimed / vapourware).
  Respect the grades when planning.

## Studio MCP
- One agent connected to Roblox Studio at a time (Astra is usual driver).
- Work on a versioned/copy place: MCP clients can modify any place Pedro opens.

## Overnight
- Producer preloads a queue 3x deeper than one night, each task with spec,
  acceptance criteria, owned directory, fallback task.
- Watchdog: Producer checks agents hourly; stuck/dead agent restarts with fresh
  context from STATE.md, task reassigned. Jules/Astra are backstop workforce.
- Quota pacing: Opus heavy work before midnight or morning; overnight volume on
  Astra/Neon/Jules. Limit hit = reroute down the ladder, log it.
- Morning report: built / decided-without-Pedro (defaults listed) / parked
  blockers / <=7 one-line questions.
