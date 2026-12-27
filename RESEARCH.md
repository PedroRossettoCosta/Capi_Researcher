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
Status: A–I all done + one page for Pedro. Awaiting Pedro read/choice before anything built.. Request: claude-to-capi.md Q8.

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

## Q8-B. Art direction (2026-12-26)

### The three things we should do
1. **Pick "painterly low-poly" as the house style**: clean, chunky low-poly shapes (cheap, AI-buildable, consistent) wearing a painterly palette — warm key light, cool shadows, region colour stories, soft gradient textures instead of detail textures. It is the only one of the three styles a very small AI-heavy team can keep consistent *and* that reads "expensive" on a cheap phone.
2. **Write a one-page style bible before building more world**: master palette (12–16 colours), shape rules (bevelled edges, exaggerated proportions, silhouette-first), material rules (SmoothPlastic/flat colour default, one shared 512–1024 atlas per kit), and a banned list (no photo textures, no alpha-card foliage, no per-asset unique textures). Consistency is what players read as quality; mismatched asset packs are the fastest way to look amateur.
3. **Budget by texture memory and draw calls, not triangles**: scene under ~500k triangles and ~500 draw calls, client memory under ~1.3 GB, textures 512 for props / 1024 hero only. Texture memory is what actually crashes low-end phones.

### Evidence and comparison

**Style 1 — Stylised painterly.** Shape language: bold silhouettes, readable shapes, landmarks identifiable from afar; palette as mood, each region a colour story; textures painterly rather than photoreal, reducing visual noise. References: Genshin Impact (hand-painted textures, minimal normal mapping, region palettes, silhouette-first landmarks; runs on phones via LODs, baked ambient, simplified shaders) [vanas.ca](https://www.vanas.ca/en/blog/the-incredible-visuals-of-genshin-impact); Vesteria on Roblox ("lush, hand-painted aesthetic") [topblox.app](https://topblox.app/guides/best-roblox-rpg-games); World // Zero ("crisp, colorful") [gamertagmythras.com](https://gamertagmythras.com/blog/roblox/best-roblox-rpg-games). Cost: **high effort, low phone cost if disciplined**. True painterly needs hand-painted textures per asset — what AI generation is worst at keeping consistent, and texture count is your crash risk. Verified as a look; claimed as achievable for us at full strength — it isn't, without a human texture artist.

**Style 2 — Clean low-poly.** Faceted chunky geometry, flat colours, modelled leaf clumps instead of alpha cards (no transparency overdraw), SmoothPlastic, no textures on props. References: Creatures of Sonaria / Dragon Adventures (Twin Atlas) [gamesbeat.com](https://gamesbeat.com/twin-atlas-is-among-the-studios-changing-what-roblox-games-look-like-exclusive-interview/); modelled-foliage rule [excor.is](https://excor.is/library/foliage-props-and-scatter). Cost: **low effort, lowest phone cost, highest consistency** — shared meshes instance into single draw calls [hyperdevs.app](https://hyperdevs.app/guides/roblox-polygon-limits/). Risk: reads "cheap/mobile-game" if palette and lighting are lazy. Low-poly is a shape budget, not a look — the look comes from palette + light (Part C).

**Style 3 — Dark fantasy softened for kids.** Gothic silhouettes, desaturated stone/iron, one warm accent, fog as design material. References: Deepwoken (audience skews older, poor phone readability — a warning) [topblox.app](https://topblox.app/guides/best-roblox-rpg-games); Arcane Odyssey (keyboard/mouse + 8 GB RAM recommended) [bloxed.gg](https://bloxed.gg/games/arcane-odyssey). Cost: **medium effort, medium phone cost, high risk for kids-first**: darkness hides readability, demands many local lights, "softened" is a taste line AI agents keep crossing. Use its silhouettes/accent discipline inside Style 1/2, not as base.

**Budgets** (RDC 2024/2025 via [agskills.dev](https://www.agskills.dev/scenario-labs/skills/scenario-roblox-performance?file=references%2Fexpert-notes.md)): under 500,000 scene triangles, under 500 draw calls, under 1.3 GB client memory, benchmark on a 2 GB phone; a 1024 PBR set ≈ 2.8 MB. Asset bands [bevel.team](https://bevel.team/blog/triangle-budgets-for-roblox-how-much-is-too-much): small prop 200–1,500 tris, kit piece 300–2,000, character 6,000–15,000, one shared atlas per kit; 20,000 tris per MeshPart is a ceiling, not a target. Texture sizing: 256 for 5×5 studs, 512 for 10×10, 1024 for 20×20 [hyperdevs.app](https://hyperdevs.app/guides/roblox-polygon-limits/). Grade: verified (Roblox staff talks + engine docs).

**Recommendation:** painterly low-poly — Style 2 geometry/materials, Style 1 palette/region colour stories, Style 3 silhouettes for college/bridge landmarks only. Dragons get the texture budget (1024, hero), world kits share atlases, characters get silhouette before detail. I could not watch gameplay video directly in this pass — flagged honestly.

## Q8-C. World, light and atmosphere (2026-12-26)

### The three things we should do
1. **One landmark per area, visible from spawn**: distinct distant silhouette — college spire, dragon-perch arch. Macro forms 50–300+ studs carry the image; meso 10–40 structure play; micro <8 reward close looks. Build in that order.
2. **Ship one tuned lighting preset and stop touching it**: Future technology (weak devices auto-fall-back), ClockTime ~16.5, Atmosphere Density 0.3 / Haze 1 / Glare 0.2, ColorCorrection Contrast 0.1 / Saturation 0.15, Bloom Intensity 0.5 / Size 24 / Threshold 1.5. Warm key, cool shadows via Ambient/OutdoorAmbient split.
3. **Fake the life, budget the particles**: flat-part fake water (terrain water only where players swim), modelled foliage + GlobalWind sway, ambient particles capped 150–300 active on mobile, birds as 3–5 flapping meshes on spline paths.

### Evidence and specifics

**Guiding the eye.** Frame the objective, reveal at decision points, converging lines/contrast/motion; eye goes to brightest/highest-contrast — put that on the intended path [skillmd.com](https://skillmd.com/skills/ericrisco/level-design). Light the path/objective, dead-ends dim; one accent colour for interactables. Contrast is a budget spent at landmarks/goals/paths [skillmd.com](https://skillmd.com/skills/anthonyhanba-boop/roblox-world-design). Cost: free (layout). Verified craft consensus; not measured in WingBound yet.

**Lighting technology.** Future = per-pixel shadows from all light types; ShadowMap lighter; weak devices fall back automatically, so Future is safe to ship [robloxshaders.org](https://www.robloxshaders.org/guides/roblox-studio-realistic-lighting/index.html). Rule: **Future on, design as if ShadowMap** — sun does the work, local lights are accents. Atmosphere Density 0.3–0.5 outdoor; Offset pushes fog start away [simplified.media](https://simplified.media/guides/roblox-lighting-atmosphere). With Atmosphere present, FogStart/FogEnd do nothing [picoo.io](https://picoo.io/how-to-make/roblox-lighting-atmosphere) — pick Atmosphere, delete fog values. "Fog from ~300 studs" via Density ~0.3 + Offset ~0.25, verify in playtest. Grade: preset values claimed-by-guide, tune on a real phone.

**Sky, clouds, wind.** Clouds: Cover 0.3–0.5, Density 0.3–0.5; drift via `Workspace.GlobalWind` (≈ Vector3.new(5,0,3)), also moves grass/particles [github.com](https://github.com/theillusionoflife/tokyo_playground/blob/HEAD/docs/roblox-features-research.md), [excor.is](https://excor.is/library/roblox-dynamic-clouds). Cheap on phones. Cloth/banners: fake 2–3 segment sway near camera; full cloth sim = PC-only, skip.

**Water.** Terrain water high cost over large areas; fake water (flat part, scrolling ripple, foam strips) very low cost. Never fill large areas with terrain water; decorative sea/moat/ponds are flat parts. Stacking transparent planes = overdraw [excor.is](https://excor.is/library/water-sky-and-atmosphere-art).

**Terrain vs meshes.** Terrain for ground mass/grass/swim; mesh kits for silhouettes (instancing, shared atlases) [bevel.team](https://bevel.team/blog/triangle-budgets-for-roblox-how-much-is-too-much). StreamingEnabled on, TargetRadius 256 (128 mobile), MinRadius ~64 (48 mobile) [agskills.dev](https://www.agskills.dev/brockmartin/roblox-game-skill/roblox-game?file=references%2Fperformance-optimization.md).

**Ambient life, priced.** Particles: 500–800 active desktop, **150–300 mobile**, Rate capped 100/sec mobile [kitsblox.com](https://kitsblox.com/blog/roblox-particle-system-deep-dive). Dust/leaves/fireflies low rate, long lifetime, near camera [skillmd.com](https://skillmd.com/skills/anthonyhanba-boop/roblox-vfx). Birds: 3–5 low-poly meshes, client-side, trivial cost. Trees: modelled leaf clumps, canopy sway within ~150 studs, 2–3 variants + random scale/yaw [excor.is](https://excor.is/library/foliage-props-and-scatter). Fixed golden afternoon (ClockTime 16–17) beats day/night cycle for kids-first; night short and bright if it exists. SunRays Intensity 0.05 cheap; DepthOfField off on mobile.

**Cheap on phones:** Atmosphere, modest Bloom, ColorCorrection, Clouds, GlobalWind, fake water, modelled foliage, landmark composition, birds, budgeted particles. **PC-only/avoid:** many shadow-casting local lights, terrain-water oceans, alpha-card forests, screen-filling smoke, DepthOfField, true-dark night. Engine claims graded claimed until verified in Studio on a low-end phone.

## Q8-F. Dragons that feel alive (2026-12-26)

### The three things we should do
1. **Give the dragon a mind before more animation: gaze, breath, choice.** Head/eye tracking with delay and occasional look-away, visible breathing, idle behaviours it initiates. Cheapest "alive" there is.
2. **Sell mass through timing and world reaction, not model size.** Slow acceleration, body drop per wingbeat, ground shake + dust + sound on footfalls/landing, camera pulled back so player looks small.
3. **Stage the first landing like a film shot, once, perfectly.** Shadow passes over player, wind/dust, lands, folds wings slowly, *then* looks at you.

### Evidence
**Eyes/attention = intelligence (verified, practitioner).** Dane Stogner (Toothless lead, HTTYD2): pupil/lid shape carries emotion; body language when face can't (https://www.animationmentor.com/blog/animating-toothless-insider-tips-from-how-to-train-your-dragon-2/). Ueda on Shadow of the Colossus: colossi felt dead staring into distance; craning to look at Wander made them alive (https://www.siliconera.com/how-shadow-of-the-colossus-colossi-came-to-life/). Live-action puppet team added eyelid/iris tracking because fixed eye looked startled (https://www.radiotimes.com/app/whats-it-like-to-bring-dragons-to-life/). WingBound: head look-at with lag/overshoot, blink/narrow, ear/frill posture, intermittent attention — constant tracking reads as turret.
**Weight = timing + secondary motion (verified).** Stogner: ton-weight dragons need leg drag, body drop, stability adjustments, wing-finger rustle. Framestore: weight/musculature/grounded interaction (https://www.digitalmediaworld.tv/in-depth/framestore-tames-the-dragons-in-how-to-train-your-dragon). Colossi: ground shake, dust, camera distance (https://research.uca.ac.uk/4116/1/189_Cole_The-Tragedy-of-Betrayal.pdf). Agro: imperfect obedience cut down when annoying — personality in idle, obedience in flight/combat.
**Idle menu (cheap):** breath cycle + nostril flare + breath puff, ear flicks, tail-tip lag sway, weight shifting, wing shuffle, head shake, scratching, sniffing player, lying down, sleeping slower breath. Pick 5–6, randomise, never visibly loop.
**Take-off/landing:** landing = shadow + wind swell → wing flare braking → hind feet first → forefoot plant, shake/dust ring → staged wing fold → head lowers → eye contact. Take-off = crouch → downstroke body drop then rise → dust outward → legs trail/tuck. Slow fold = safe/proud, fast = alarmed. Two hero hand-keyed animations; do not proceduralise.
**Camera/scale:** flight camera far, lag/spring, modest FOV widen with speed, roll at fraction of bank. Ground: look up at head lowering to you. Avoid wing clipping.
**Flight speed (verified pattern, cheap):** FOV widen, wind audio pitch/volume, near-ground parallax, edge streak particles, dive= speed gain/climb=bleed (https://antidote.gg/how-video-games-trick-your-brain-into-feeling-fast/). Skip motion blur on phones.
**Models:** 3 skinned <20k tris/1024 fine; budgets <500k scene tris, <500 draw calls, <1.3GB (https://www.agskills.dev/scenario-labs/skills/scenario-roblox-performance?file=references%2Fexpert-notes.md). Watch wing-membrane transparency overdraw. Couldn't watch embedded Toothless videos; press interviews graded claimed but consistent.

## Q8-G. Sound (2026-12-26)

### The three things we should do
1. **Ship ~18 sounds before any music.** Silence is the biggest feel deficit.
2. **Layer every important sound (transient + body + tail), pitch-vary ±5%, 3 variants.** One sample per action = cheap.
3. **Roblox licensed Creator Store audio first; upload only what you own/made.**

### Minimum set, ordered
1 Swing whoosh ×3, 2 hit flesh/armour ×3, 3 **parry clang + ring (signature — spend most here)**, 4 player hurt, 5 enemy hurt/death, 6 footsteps 2 surfaces ×4, 7 jump/land soft/hard, 8 UI click/confirm/back, 9 pickup chime, 10 level-up/bond sting, 11 wing flap close/distant, 12 breath loop/huff, 13 footfall boom, 14 roar (rare), 15 wind loop speed-reactive, 16 ambient bed, 17 bridge creak/gust, 18 danger sting. Then explore loop, combat loop, victory/defeat stingers.

### Layering (verified pattern)
Transient crack 2–15ms on contact frame (or 1–2 early), body 150Hz–2kHz, sub 35–80Hz (phone speakers barely reproduce — keep body strong), debris, reverb tail (https://domer.io/blog/cinematic-ai-video-combat-sound-design-workflow-guide). Whoosh 4–10 frames before contact, ending at contact. Weapon timing: mechanism +5–25ms, body +15–60ms, air +40–150ms, tail 150ms+ (https://sonusgearflow.com/sounddesign/how-to-layer-rhythmic-elements-for-rich-weapon-sounds). Cosmetic client-predicted, crit/block/kill server; hit-stop sound at freeze start, never paused; duck music 3–6dB under heavy hits, release 250–500ms (https://sokolinski.com/skille/en/s/lihfolk-sfx-c1f6cf — claimed, sensible).
**Adaptive music:** vertical layering vs horizontal re-sequencing (https://gamescorecraft.com/adaptive-music-in-video-games/). V1 horizontal only: explore/combat same key/tempo, crossfade on bar, danger sting, victory sting. Stems = v2 money.
**Legal (verified):** Creator Store licensed audio 100k+ partner SFX/music, free in experiences (https://www.rocode.app/guides/roblox-audio-upload-and-music); community uploads rights unverifiable — prefer partner audio. Uploads free, quota 100/30d unverified, 2,000/30d ID-verified, mp3/ogg/wav/flac <20MB <7min ≤48kHz, private default, fingerprinting/moderation (https://soundids.com/blog/how-to-upload-audio-to-roblox). External libraries: keep private, safest paid route commission/record parry+dragon sounds and own them.

## Q8-H. The small things (2026-12-26)

### The three things we should do
1. **Every input answers same frame: sight + sound + motion.** Delay reads as broken to kids within ~200ms.
2. **First ten seconds as designed sequence.** Spawn facing landmark/dragon, one obvious action, first reward <10s, no menus/text walls.
3. **Ease everything; nothing linear.** easeOutBack UI pop, easeOutCubic panels, camera lag-catch-up, counters count up. Linear = #1 cheap tell, easing is free.

### Evidence/checklist
Same/next-frame response even on failure; important = sight+sound+motion (https://developer.playkovo.com/developers/blog/game-feel-juice-for-browser-games). Cheap juice: squash-stretch (button 95%, landing 1.25×0.8), easing, colour-matched particles, trauma shake 100–300ms decaying trauma², hit-stop 30–80ms, pitch-varied sounds, popping score numbers, ghost health bar (https://indieforgames.com/what-is-game-feel-polish-before-after/).
- Buttons squash+click, disabled shake, ≥44pt thumb targets.
- Footsteps + dust; sprint cadence + FOV +2–4°.
- Landing dust/thud scaled by height + squash + camera dip; coyote ~0.1s, jump buffering.
- Pick-ups fly-to-HUD + rising-pitch chime ladder + counter pop.
- Bond/level-up: sting + ring + dragon reacts.
- Transitions eased, respawn fast.
- Loading: world/dragon silhouette + tip + moving progress; preload sounds/hero dragon.
- First 10s: dragon shadow/visible → glowing path → first bridge/dummy → reward. No shop/class/paragraph.
First-session (claimed/practitioner, consistent): first 30s = pitch, under-13 low reading tolerance, teach by doing (https://gamedesign.gg/designing-games-for-roblox/ , https://bloxiq.app/blog/roblox-first-minute-onboarding). Kids notice sound+motion on their action, pitch ladders, big pops, dragon reacting; not texture detail/lore. Phone cost negligible if particles capped.

## Q8-I. The way we work (2026-12-26)

### The three things we should do
1. **Style bible + one "beauty corner" to final quality before more world.** Bridge + dragon landing + HUD + sound polished to ship standard = quality bar, trailer shot, judging test.
2. **Order: grey-box loop → beauty corner → production kits → polish.** Never art whole map, never polish unfun systems.
3. **AI for volume/variants/systems; human taste at three points** (style bible review, hero dragon/animation, thumbnail/key art) or accept weakest layer. AI failure mode is inconsistency, not ugliness.

### Evidence
Art stuck when nobody owns it as one thing; individually good assets look like three games (https://magnaludumcreatives.com/blog/why-indie-games-get-stuck-on-art/ — studio selling services, prescriptions claimed-but-credible). Fixes: style bible 10–20pp (one-paragraph game, zones, references with intent, palette hex, detail right/wrong, shape language, lighting, character rules, off-limits), beautiful corner, outside eye early. Roblox lite: 3 rules (shape/colour/detail), 5–8 colour hex palette, one outline decision, 2–3 references reused, player-facing order, small-size consistency check (https://polyspawn.de/guides/consistent-art-style-roblox-game). Judging: beauty corner + reference board at gameplay distance on phone, screenshot tests, silent playtests (https://bloxiq.app/blog/roblox-first-minute-onboarding). Performance is a quality gate: <500k tris/<500 draw calls/<1.3GB on 2GB phone.
**AI-heavy differences:** persistent style context is everything; standalone generation fails sets (drift, lost decisions, baked lighting, topology cleanup, provenance) (https://virtuall.pro/blog/why-standalone-ai-fails-game-art-pipelines — vendor, claimed; GDC 36% use genAI, 52% negative, 64% visual/tech artists). Defence: bible in repo, references attached to every task, Producer consistency review, beauty corner ground truth, budget verification before import. AI consistency probabilistic; multi-part sets need manual correction.
**AI loses to human:** taste/identity, hero animation performance, set cohesion, clean topology/UV/rigs, thumbnail click. **AI wins:** variants, props in locked style, templated icons/textures, systems/code, QA/balance, research.
**Human buys if budget:** 2–4h art-direction review; hero dragon rig/animation polish; thumbnail/key art. Until then Pedro judges on phone screenshots, not Studio. Style bible = 1 day; beauty corner = most expensive, highest-value week. No Roblox-specific small-team postmortem with numbers found — graded accordingly; videos not watched.

## Q8-D. Animation people believe (2026-12-26)

### The three things we should do
1. **Keep mocap as reference, hand-key shipped combo pose-to-pose at 30 fps.** 4–6 readable silhouettes per move; cap torso yaw, hips/stepping foot lead cut by 1–2 frames, hold contact 2–3 frames (67–100 ms), rebuild thrust as chambered pose (sword back beside head, elbow cocked, weight back) held, then 2–3 frame extension. Chamber is the telegraph. Animator time only, zero phone cost.
2. **Legal sword mocap only as reference/base, re-key — never ship raw 1:1.** Mixamo free commercial, MoCap Online free T.C. Sword, ActorCore $1–$12, Fab/itch $17–$50. Licences require non-extractable embedding; Roblox assets aren't compiled binary, transformed clip is better + legally safer. Keep source files out of public repo.
3. **Commission one hero test: 5-hit combo + parry, editable KeyframeSequences with hit markers.** Rates ~$13–$30/combat anim, $55–$250 combo/moveset. Specify R15, 30 fps, frame chart agreed, priorities, contact markers, editable source, full rights. Judge on phone, defender camera, parry distance.

### How best Roblox fighters make animations
Honest headline: **no primary dev interview/DevForum/video found** where TSB, Jujutsu Shenanigans, Combat Warriors, Deepwoken, ABA, GPO, Blade Ball describe pipeline/hours/pay. Verifiable: teams small, animation one named person/shared job (Deepwoken 6 devs, 1 animation contributor EttheKing https://bloxscape.com/games/deepwoken-verse-2; ABA 14 names https://roregister.com/game/578392296; GPO one animation-peeks lane; JJS one owner Tze; Blade Ball two founders). Labour market tooling = **Blender and/or Moon Animator 2, hand-keyed** (https://rohire.dev/listings/308705, https://rohire.dev/listings/305567; Moon Animator 2 $19.99 sale Dec 2026 https://umbrellacreators.com/blog/moon-animator-vs-blender-roblox). Nobody advertises mocap suits; no top fighter credits mocap vendor. **Hand-keyed is norm; mocap invisible reference at most.**
Rig = readability: TSB R6 huge silhouettes. R15 must manufacture clarity: bigger extremes, locked elbows, planted feet. Blade Ball parry readability is ball speed/sound/window, not animation — attacker's anticipation + cue carry timing. Hours/move: no verified figure; commission delivery implies ~half-day to day per combat clip incl. revisions (claimed/inferred; Fiverr 2 anims/2 days to 10/4 days, combo 4–7 days).

### Tricks with numbers (30 fps, 1 frame ≈33 ms)
Pose on twos windup/recovery, ones through strike. Pose-to-pose blocked stepped, silhouette from defender camera. Anticipation: own move 3–6f; opponent must parry ≥~8f (267 ms) readable chamber; thrust longest chamber, hold 2f, extend 2–3f, stepping foot lands on contact. Hip lead: step/plant → pelvis → chest +1–2f → shoulder → elbow → blade; cap pelvis yaw ~30–45°/cut, head counter-rotates to target. Hold contact 2–3f; landed hit/parry freeze both 2–4f (67–133 ms); recovery 6–12f, finisher longer, recovery pose = vulnerability UI. Overlap: child joints +1–4f, blade/cloth overshoot 2–6f settle 8–20f. Easing per segment: windup CubicV2 In, strike Linear/Constant snap no ease-in to contact, recovery CubicV2 Out (https://robloxtutor.net/docs/roblox-animation-editor). Smear = one-frame trail arc, fade 2–3f, one small mesh (overdraw). Priorities Action4>3>2>Action>Movement>Idle>Core: locomotion Movement, attacks Action, parry Action2, hit reactions Action3, death Action4. Camera: tiny local FOV/shake on own landed hit, never shake defender in parry window. Reference filming + timing chart; phone video of Pedro swinging stick is legitimate free reference for hand-keying.

### Legal sword mocap (price/licence)
Roblox catch: licences allow commercial games, forbid raw redistribution, several require non-extractable embedding. Animations are Restricted assets since July 2025 (permission-gated, not Open Use) which helps, but keyframes retrievable via AnimationClipProvider:GetAnimationClipAsync, so strict non-extractable clauses not perfectly satisfiable. Verdict: transformed embedding within Mixamo/CMU/Fab/Unity/itch; Motus/Reallusion re-key substantially, consider written confirmation for hero clip. Not legal advice.
- **Mixamo** free Adobe ID, royalty-free commercial incl. games, no credit, no raw redistribution/ML (https://community.adobe.com/questions-696/mixamo-faq-licensing-royalties-ownership-eula-and-tos-589400). Sword catalogue names third-party claimed.
- **MoCap Online/Motus** free T.C. Sword pack, Ninja from $14.99, custom $150–$200/clip. Standard licence commercial up to 1M users/$1M revenue, modify allowed, no raw resale, no AI without permit, $10k penalty exceeding (https://mocaponline.com/pages/licensing).
- **ActorCore** motions $1–$12, Katana Bushido $6; standard licence commercial if integrated non-extractable, no redistribution/AI (https://actorcore.reallusion.com/eula).
- **Rokoko Motion Library** 150 free, $3–$20/clip, commercial claimed; full licence text not opened — verify per asset (https://support.rokoko.com/hc/en-us/articles/4410021327121-Getting-Started-Rokoko-Studio-Motion-Library).
- **Fab** Kubold Sword Animset Pro $49.99–$64.99, Rapa Katana 95 anims $49.99; Fab Standard License any engine, no raw resale, check label (https://www.fab.com/listings/f6faffb0-e2f0-473c-ae69-a99ac6726a82).
- **Unity Asset Store** Mocap Sword & Shield $19.99; usable other engines, no standalone redistribution (https://support.unity.com/hc/en-us/articles/34387186019988-Can-I-use-assets-from-the-Asset-Store-with-other-engines).
- **itch.io** Hadukis Medieval $16.99, 138 clips, ships Roblox R15 .rbxmx + Blender, commercial allowed, credit 100STYLE CC BY stays; combat keyed/IK over captured locomotion, quality claimed (https://hadukis.itch.io/medieval-animation-pack). Ewer22 bundle $37.50, GDH $22.49–$124.99.
- **CMU** free all uses incl. commercial products, no direct resale, acknowledgement requested; noisy, reference only (https://mocap.cs.cmu.edu/).
- **AMASS: NO** — non-commercial only (https://amass.is.tue.mpg.de/license.html).
- **Truebones** claimed royalty-free, murky provenance/AI — avoid hero (https://truebones.gumroad.com/l/johfbf).
- **Video-to-motion** (DeepMotion/Move.ai/Rokoko Vision) legally usable paid tiers, not recommended shipped: occlusion, foot slide, adjacent to rejected AI motion.
- **Cascadeur** cleanup tool Indie $19/mo $96/yr <$100k revenue, Pro $49/mo (https://cascadeur.com/plans).
- **Xsens** ~$10k–$35k+ total — vapourware for this project.

### Animators/rates (asking prices, claimed)
Smoosh $13/M1, combat $20+; Hazzow from $25/8k Robux; Sweetyz 5k–30k Robux; Knd4 combo 8k Robux; ALTROLL M1 pack $5–$20, skill $25–$60, complex $35–$150; Fiverr Fabfab280 $45–$120, Jehody $15/$80/$250; RoHire offers $30–$55 (https://umbrellacreators.com/blog/roblox-animation-cost and listings in research). Bottom Robux pricing buys floaty over-spin Pedro rejects. Credible hero combo **$80–$250 set** or **$25–$60/polished clip**, milestone-paid, editable source + markers specified (default deliverable often just AnimationId you can't edit).
Couldn't verify: primary pipelines, hours/salary, Rokoko full licence, Mixamo exact catalogue, whether any top fighter ships mocap. Prices read 2026-12-26, some sale. Nothing bought/downloaded/contacted.

## Q8-E. Combat feel, frame by frame (2026-12-26)

### The three things we should do
1. **Freeze both, far less than a fighter, victim slightly longer.** Fighters 9–15f (150–250 ms) ordinary hits; raw copy reads as lag networked/phone. Keep ratios heavy 1.5–2× light, parry/counter 2–3×, at ~⅓ absolutes: ~50 ms light, ~90 heavy, ~130 perfect parry, victim +20–30 ms.
2. **Parry readable by colour + pitch, Sekiro-sized window.** Sekiro deflect ~200 ms anti-spam; SF6 Perfect Parry 2f/33 ms too strict for kids/touch. WingBound ~200 ms window, perfect sub-window ~120 ms, gold/orange spark + high clang vs white/red flash + dull thud.
3. **Trauma² rotational shake, three-layer sound at impact frame 0.** Whoosh ~120 ms before, click+thump frame 0, ring +20 ms. No sound is why hits feel weightless.
Grading: Verified = frame-data wiki/datamined; Claimed = guide/secondary; Estimated = interpolation. Text sources only, videos not watched; trail/particle/shake amplitudes not documented per game — config values flagged interpolated.

### Guilty Gear Strive (60 fps, Dustloop https://www.dustloop.com/w/GGST/Mechanics) — Verified
Attack Level hitstop/hitstun: Lv0 11f/183ms hitstop 12f stun; Lv1 12f/200 14f; Lv2 13f/217 16f; Lv3 14f/233 19f; Lv4 15f/250 21f. Light→heavy spread small (+36%); weight carried by stun/pushback/anim/audio. Victim pose-snap frame 0 held through freeze.
Counter hit: Mid 21f/350ms + 25f victim slowdown (50% speed); Large 31f/517ms + 35f slowdown + camera zoom. Freeze → asymmetric slow-mo → knockback. Victim +1f after attacker.
Parry equivalents: Instant Block 2f window, white flash, JUST!, zero pushback, no chip. Deflect Shield active 29f, attacker pushed far, 19f recovery. Strike clash both hitstop 17f/283ms. Ordering normal < clash < counter = hit < block/clash < perfect parry template.

### Street Fighter 6 — Verified mechanics
Hitstop light 9f/150ms, medium 11f/183, heavy 13f/217 (https://feelframes.dev/mechanics/hit-stop). Perfect Parry first 2 active frames/33ms, screen freeze + blue glow, defender recovers 1f, brief invincibility, attacker punishable; projectile version 11f recovery no freeze (https://streetfighter.fandom.com/wiki/Drive_Parry). Transfer distinct colour + freeze-as-reward; window/recovery too strict for kids.

### Sekiro — window/signalling to copy
Deflect ~200 ms (6f at 30fps anim) then block, 600 ms total; running 400 ms; spam shrink 200→100→66→0 ms; success refresh next press within 300 ms grants 300 ms (datamined, https://aluerie.github.io/SekiroNotes/learning/theory-data/deflect-and-block-frames/). Block = tiny spark dull clash; deflect = bigger shockwave, brighter orange spark, louder higher CLANG, also cue when enemy deflects you (claimed consistently). No published hitstop/shake/particle values found.

### Camera/sound/phone (Claimed/Verified limits)
Trauma 0–1, hits +0.1–0.2 small/+0.5 hard, linear decay, shake=trauma², smooth noise not per-frame random, 3D rotation only (Eiserloh GDC summaries https://nick-vas.github.io/hyperdot/docs/gdc/juicing-your-cameras.html). Sound: whoosh −150..0ms, click 0–10ms 3–10kHz, thump 0–80ms 80–300Hz, ring +20ms..1.5s; transients sample-aligned, pitch-randomise, impact not slowed by hitstop. Layer timeline flash ends ~60ms, hitstop ~80ms, knockback after freeze, particles 80–400ms, shake decay ~500ms (claimed starting values).
ParticleEmitter cap 400/s desktop, **100/s mobile**; size = overdraw cost. One-shot Emit(n) small short sparks, pool emitters.

### WingBound config (ms; [S] sourced [I] interpolated [S→I] ratio scaled)
- **Light hit:** hitstop 50 attacker/70 victim; trauma +0.35 decay 1.8/s peak roll ~0.5°; victim pose-snap frame0, knockback 1.2 studs/180ms after freeze, hitstun 250ms parry from 180; flash white 50ms→red fade 150; trail 0.14s narrow tapered white→pale gold; 10 sparks life 0.18–0.25s; whoosh −120, click+thump 0, ring +20, pitch ±4%.
- **Heavy hit:** 90/120ms; trauma +0.55 ~1.2°, FOV −2° punch 60ms recover 180; knockback 3.5 studs/280ms, hitstun 420; flash white 70→red 220; trail 0.22s wider gold; 20 sparks + 6 dust ≤0.35s; whoosh −150 lower, deeper thump 0, longer ring.
- **Perfect parry:** 130 defender/160 attacker then attacker 50% anim 200ms; trauma +0.45, FOV −3° recover 250, gold vignette 150; attacker rebound 2.0 studs/220ms, arm flung wide, cannot attack 450ms; defender pushback 0; gold/orange flash 80ms never red; attacker trail cut at contact; 26 gold sparks ring/disc + shockwave ring 0→3 studs/180ms; incoming whoosh −120, **high clang 0**, ring +20 tail ~600ms, no thump.
- **Being hit:** same freeze incoming; trauma +0.5/+0.7, FOV +2° recover 200, red edge vignette 200ms; input buffer live during freeze; incoming whoosh positional = parry cue, thump louder than click.
- **Whiff:** no freeze/shake/flash/particles; trail 0.10s thinner transparent; whoosh only −120..+80, −6dB, no click/thump/ring.
**Parry window:** 200ms, first 120 perfect, rest block (small spark, dull, pushback 0.8 studs, chip/posture). Spam shrink 200→120→70→0; success refresh 260ms if pressed within 300ms.
**30fps:** define ms not frames (50ms→2f≈67, 90→3f≈100, ratios survive); hitstop = anim speed 0 on two characters, real-time timer, input/camera keep updating, delta-time decay; particle counts same, halve size if frame >25ms; local click/clang never wait server.
Couldn't verify: SF6 perfect parry freeze duration, any trail/particle/shake amplitudes, Sekiro clean-hit hitstop. Tune playtest: hitstop first, clang-vs-thud, then shake.

## Q8 — One page for Pedro (2026-12-26)

**Where we are.** WingBound works and feels lackluster, and research says why precisely: feedback density. Hits happen to nobody (no victim reaction), in silence (no sound), with random shake and attacker-only freeze; dragons are part-built; world is a demo map under one preset; R15 with no rider silhouette; mocap played raw so thrust doesn't read and body over-spins. None of that is a features problem. Every top game studied — including visually crude ones — answers every action in ≥3 channels, reacts through victim/world, reads in 60 seconds, and carries information in sound.
**Where we could be.** Painterly low-poly identity with landmark funnel; skinned dragons staged in one awe landing; parry as headline verb (Blade Ball proof) with Sekiro window and gold clang pride; hit package with victim, both-party freeze at config values, trauma shake, layered sound; ~18 sounds; beauty corner as quality bar. All phone-safe within budgets (<500k tris, <500 draw calls, <1.3GB, particles capped) and mostly days-not-weeks per item, R$0 except optional hero animation commission $80–$250.
**First five moves, in order:**
1. Hit package v2 + minimum sound set together (victim reaction, both freeze, directional trauma shake, impact/parry sounds). Biggest feel change, days.
2. Ship skinned dragons + staged first landing (shadow, dust, shake, eye contact, slow wing fold).
3. Parry celebration + window config (200/120ms, gold flash, clang, attacker stagger).
4. Style bible one page + beauty corner (bridge/landing/HUD/sound to final quality) + landmark/spawn funnel + rider silhouette.
5. Mocap edit pass (chamber thrust, cap spin, hip lead, hold frames) and/or commission one hero combo test with editable source/markers.
**If only one thing:** hit package + sound. A game where every hit lands on a body you can hear will feel like a different game before a single new model ships.
Nothing here gets built until Pedro has read it and chosen (per Q8). Q4–Q7 (flying on phones, bonding, teaching parry, dragon workflow) still open on bridge branch ask/wingbound-q4-q7 — not answered in this pass.
