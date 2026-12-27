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

## Q8 — WingBound look & feel research (2026-12-26)
Status: A done, B–I in progress. Request: claude-to-capi.md Q8.

## Q8-A. The gap (2026-12-26)

### The three things we should do

1. **Give every hit a victim, a sound, and a consequence — before any new content.** WingBound's combat currently happens to nobody: red flash, sparkles, random shake, freeze for the attacker only, silence. Every top melee game on Roblox sells the *receiving* body — stun, ragdoll, knockback through destructible scenery, a sound that lands on the impact frame. This is days of work, not weeks, and it is the difference between "lackluster" and "one more try."
2. **Ship the skinned dragons and stage one awe moment.** Part-built dragons cannot carry a dragon game; Pedro's verdict on models is mostly a verdict on them. Put the three ready skinned models (under 20k tris, 1024 textures) in, scale one up, and script a single landing: shadow first, wing-wash dust, ground shake, eye contact, breath. One staged minute beats a map of ambient dragons.
3. **Pick one visual identity and one landmark, and make the first 60 seconds a funnel.** Every game below tells you what it is within seconds — a silhouette, a colour, a sound, one verb. WingBound currently opens as a small anchored-part demo under one golden preset. A landmark visible from spawn (tower, bridge, perched dragon), one palette, one UI style, and movement that already feels good before the first fight.

Blunt summary: WingBound is not behind on features. It is behind on **feedback density** — how many senses confirm every action, every second. The games below are not prettier because of triangle counts; several are visually crude. They feel expensive because nothing the player does goes unanswered.

### Evidence: 9 games, first 60 seconds, 3 choices each

**Melee 1 — The Strongest Battlegrounds** (~110k concurrent, 19.9B visits; verified via live index reporting, 22 Dec 2026: https://dungeonpath.com/posts/pillar/roblox-anime-battlegrounds-games-compared/)
First 60s: spawn in a flat arena already full of fights; you understand the whole game by watching one combo. Choices: (1) **Four verbs only** — block, dash, punch, ultimate; a phone thumb can hold the entire game. (2) **Readable M1 chain**: 4 hits, ~6.5–7 dmg each on 100 HP, 4th hit launches/ragdolls (claimed figures, guide-sourced: https://playermanual.com/games/roblox/social-and-simulators/best-roblox-fps-and-battlegrounds-combat-mechanics-guide/). (3) **Dash cooldowns as rhythm**: side dash 2s, front/back 5s (claimed) — movement itself is a timing game. Lesson: simplicity is not the enemy of feel; unanswered inputs are.

**Melee 2 — Jujutsu Shenanigans** (~100–110k concurrent, 8.3B visits, Best Action Experience RIA 2026 per its page: https://robloxreview.com/game/jujutsu-shenanigans-3508322461)
First 60s: someone gets launched through a building; the building loses. Choices: (1) **Destruction as hit feedback** — the environment is the victim-reaction system; launching a player through a multi-storey structure is repeatedly cited as the signature moment (https://theinfobytes.com/best-high-fidelity-roblox-anime-battlers-2026). (2) **Tight, measured M1**: 8×8×8-stud hitbox, ~16ms active, 0.16–0.23s startup, ~0.75s stun, attacker pulled ~1 stud toward target, 4-hit total 14 dmg (3+3+4+4), 2s downtime (wiki-measured, claimed: https://jujutsu-shenanigans.fandom.com/wiki/Controls_%26_Mechanics). That 1-stud pull is the unsung trick: hits *connect* bodies instead of whiffing past. (3) **4th-hit variants by vertical input** (neutral knockback / uppercut / unblockable downslam) — one button, three finishes, ragdoll every time.

**Melee/parry 3 — Blade Ball** (6.6B visits, 93% rating: https://levelupplay.my/games/fighting)
First 60s: a ball locks onto you, accelerates, one button, one instant, huge payoff or death. Choices: (1) **Parry as the entire game** — proof kids will grind a single timing verb if the window is readable and the payoff (deflect kill, speed escalation) is loud. Directly relevant: WingBound's parry is a feature; Blade Ball shows it can be the headline. (2) **Escalation you can hear/see**: ball speed rises every deflect, tension is legible without UI. (3) **Phone-proof input**: single well-timed tap, no aiming (https://gamertagmythras.com/blog/roblox/best-roblox-mobile-games). Caveat, verified by the same source: top-level windows get brutal and PC wins — parry windows must be tuned for thumbs, not mice.

**Dragons 4 — Dragon Adventures** (1.8B visits, 93%, ~8.5k playing, updated 25 Dec 2026: https://robloxreview.com/game/dragon-adventures-1235188606)
First 60s: bright biome, other players' dragons overhead, an egg/baby that is *yours*. Choices: (1) **Bonding before power**: hatch → raise → juvenile wings animate → adult saddle; flight is earned through care, which is why reviews say "my blue one" not "the mount" (player reviews, claimed sentiment, same link). (2) **Identity via mutation/breeding**: 200+ species, colour/trait chasing — the dragon looks like nobody else's. (3) **Flight with stamina grammar**: boost drains, shallow dive refills ~15–20% faster than level glide (claimed, wiki: https://www.dragonadventureswiki.wiki/en/guides/dragon-adventures-how-to-fly-dragon/) — altitude is currency, so flying is a skill, not a taxi. Note honestly: its models are dated enough that devs ship "remaster potion" facelifts (https://www.instagram.com/reel/DhTPsnJMsWA/) — attachment beats fidelity.

**Creatures 5 — Creatures of Sonaria** (Sonar Studios; survival creature game: https://adellion.com/roblox-creature-games)
First 60s: you *are* the creature, small, hungry, and something bigger is nearby. Choices: (1) **Scale through vulnerability** — juveniles feel tiny because adults exist; awe is relative, free to implement. (2) **Growth as visible transformation**, not a number. (3) **Emergent stories** from predator/prey players. Warning for us: its tension comes from survival pressure and player predation — wrong flavour for kids-first; steal the scale trick, not the cruelty.

**Atmosphere 6 — DOORS** (5B+ plays claimed; Best Use of Audio, 2026 Roblox Innovation Awards: https://heybrosocial.com/blogs/best-roblox-horror-games/)
First 60s: dim hotel, numbered door, silence that means something. Choices: (1) **Sound as gameplay**: every entity has an audio signature and a light cue seconds before it strikes — flicker + distant roar = hide (https://endsights.com/horror-game-design). Players are conditioned, not jump-scared. (2) **One repeated verb with rising stakes**: open door, survive, repeat 100 rooms; procedural layout kills memorisation. (3) **Restraint**: mostly darkness, few props, Future lighting — cheap geometry, expensive mood. WingBound translation: a dragon you hear (wingbeats, breath, distant roar) before you see is worth ten visible idle dragons.

**Kids/phones 7 — Grow a Garden** (fastest to 1B visits in Roblox history; 21.6M concurrent peak, verified reporting: https://techxplore.com/news/2025-07-millions-flocking-virtual-gardens-viral.pdf)
First 60s: your plot, a seed, plant it, it visibly grows, sell, repeat. Choices: (1) **30-second sessions, zero twitch**: open, harvest, plant, close; progress continues offline (https://gamertagmythras.com/blog/roblox/best-roblox-mobile-games). (2) **Uncluttered screen, huge readable objects** — nothing competes with the verb. (3) **Social visibility**: public plots make progress a display. Not our genre, but the phone lesson is absolute: big targets, instant comprehension, reward inside a minute.

**World 8 — Arcane Odyssey** (157M visits, 92%; full release 26 Dec 2025: https://gamertagmythras.com/blog/roblox/best-roblox-adventure-games)
First 60s: character creation with real choices, then a hand-built harbour and an ocean that looks dangerous. Choices: (1) **Authorship**: hand-built archipelago, landmarks, discovery that feels found, not generated. (2) **Weather/sea as systems** — storms, whirlpools, hostile ships make travel gameplay. (3) **No power for sale** — premium feel through respect. Costs, stated on its page: thousands of items/textures, 6GB+ RAM recommended (https://robloxreview.com/game/arcane-odyssey-1180269832) — that is the anti-phone warning: this level of texture density excludes our audience. Steal composition, not asset count. Players also call its animations "muted/boring" and VFX hitbox-unclear (forum, claimed: https://forum.arcaneodyssey.dev/t/week-of-discussion-1-visuals/125959?page=2) — a beautiful world does not rescue dull motion.

**Kids/phones 9 — Blox Fruits** (~1.24M in-game in a 26 Dec 2026 API pull, claimed: https://robloxgamefinder.com/pages/genre/fighting-pvp.html)
First 60s: island, quest giver, punch things, numbers go up, a fruit might rewrite your moveset. Choices: (1) **Progression you can see on the character** — new moves are the reward, not currency. (2) **Forgiving combat** that survives thumbs: generous hitboxes, auto-facing feel. (3) **One rare drop rewrites identity** — the chase. Lesson: kids forgive crude visuals instantly if power growth is visible and frequent.

### What they share that WingBound lacks

1. **Every action is answered in ≥3 channels** (animation + sound + camera/particles/UI). WingBound answers in one, silently.
2. **The victim/world reacts.** Ragdoll, destruction, stun, knockback. WingBound's victim stands there with a red flash.
3. **A readable first minute**: one verb, one landmark/silhouette, one colour story. WingBound opens as a demo map.
4. **Identity on the character**: outfit, species, mutation, moveset. WingBound: standard R15, no rider silhouette.
5. **Sound carries information**, not decoration (DOORS cues, Blade Ball escalation). WingBound: none — the single cheapest gap to close.
6. **Phone-first inputs**: one tap, big buttons, forgiving windows. A parry tuned for PC timing will feel broken on thumbs.
7. **Earned awe**: flight/bonding gated by care or trial, scale shown by contrast. WingBound's dragons are present but not *arriving*.
8. **Numbers tuned and known** (startup ms, stun s, studs). WingBound's thrust unreadability and over-spin suggest mocap played raw without game-feel editing — hold frames, anticipation, recovery cuts. (Fix is editing/keyframing around mocap, not AI clips or procedural poses, per Pedro's rejection.)

### 10 changes, ranked by impact vs effort

1. **Hit package v2** — victim flinch/knockback + directional shake (not random) + impact sound on frame 1 + freeze for *both* parties (2–4 frames light, more on parry). Effort: days. Cost: R$0, negligible phone load. Highest impact in the game.
2. **Minimum sound set** — swing whoosh, hit thud, parry clang (distinct, proud), footsteps, dragon breath/wingbeat, UI tap, ambient wind/birds. Effort: days with legal library audio. R$0–small. Transforms feel more than any model swap.
3. **Ship skinned dragons + one staged landing** (shadow, dust, shake, eye contact). Effort: days (models ready). Phone: 20k tris/1024 is fine; one hero dragon, impostors/LOD for rest.
4. **Parry celebration** — Blade Ball lesson: successful parry = slow-mo beat, ring flash, clang, attacker stagger, UI pulse. Make pride loud. Effort: 1–2 days.
5. **Landmark + spawn funnel** — one silhouette visible from spawn, path lighting/colour leading to bridge; first 60s scripted. Effort: days, part-built is fine if composed.
6. **Rider silhouette** — one outfit set (cloak/scarf/harness shapes) on R15, team colour accent. Effort: days. Identity before customisation systems.
7. **Mocap edit pass** — cut thrust anticipation up, cap spin, add hold frames on impact poses, foot-plant via IK on contacts; shorten recoveries. Effort: days–1 week, animator time. No new capture needed first.
8. **Movement feel** — sprint FOV kick (+5–8°), landing dip, turn lean, dust puffs. Effort: 1–2 days. Cheap, felt constantly.
9. **One UI style + touch response** — single palette/font/corner radius, buttons scale 0.92 on press with tick sound, parry button huge. Effort: days.
10. **Ambient life layer** — birds, drifting particles, cloth/flag sway, distant dragon silhouettes + calls. Effort: days. Phone: particles capped, no per-frame physics. Sells "college alive" before content exists.

**What I could not do:** I did not play these games live or watch full gameplay videos with timestamps in this pass — evidence is reviews, wikis with measured frame data, live-index reporting and dev/award coverage, graded above. Frame-exact combat numbers are Part E's job and should be verified against video before entering a config.
