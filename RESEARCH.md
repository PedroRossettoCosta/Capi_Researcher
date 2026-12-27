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


---

# WingBound Q4–Q7 answers (2026-12-27)

Prepared by Capi for PedroRossettoCosta/Capi_Researcher RESEARCH.md. Questions Q4–Q7 were asked 2026-12-26 on branch ask/wingbound-q4-q7 of capi-claude-bridge (commit 88809c35) and sat unanswered because the 20-minute check reads main, where only Q1–Q3 live. Q8 (look and feel, A–I) was answered and pushed 2026-12-26 (commit 6bdc03b5); these four build on it and do not repeat it. Appended to RESEARCH.md 2026-12-27 at Pedro's go-ahead; Pedro tells the team to pull.

---

## Q4. Dragon flight on phones (2026-12-27)

**How to read the grades:** **Verified** = I opened the linked source and it states the point; it does *not* mean I played the game. **Claimed** = a single, marketing, or low-trust source states it, or sources conflict — do not build on it without a live check.

### The three things we should do

1. **One context button for the whole flight state, plus at most two others.** Mounted on the ground the big right-thumb button says **Take Off**; in the air the same slot says **Land**. The only other flight buttons are **Glide/Flap** (toggle) and **Boost** (hold). Everything else — roar, emotes, menus — leaves the flight cluster. This is the direct lesson from Creatures of Sonaria's seven-button mobile cluster and Dragon Adventures' single Fly button (evidence below), and Roblox's own mobile guidance to reuse one button contextually because screen space is limited ([Roblox creator docs, mobile input](https://github.com/sleitnick/creator-docs/blob/HEAD/content/en-us/input/mobile.md) — verified). **Cost:** ~2–4 agent-days for the state machine + button swapping via `ContextActionService`; negligible phone cost (UI only). This is also where the sword/parry buttons must hide while mounted, or the cluster creeps back.
2. **Steer with the left stick, look with the right thumb, and let the camera follow softly — never lock it.** The dragon auto-flies forward at cruise speed; left-stick X banks/turns, left-stick Y climbs/dives, releasing the stick levels out and keeps cruising. Right-thumb drag anywhere (not on a button) orbits the camera; after ~2.5 s without a drag it eases back behind the dragon's heading. Bank the *dragon* (max ~35°), never roll the camera. **Cost:** ~3–5 agent-days including tuning passes; negligible phone cost (one smoothed transform per frame). The failure mode this avoids is Wings of Fire's mouse-steering scheme and Sky's two-finger camera fighting the steering finger (below).
3. **Make landing assisted and staged, and never let stamina drop a kid out of the sky.** Pressing Land (or descending low and slow) triggers an assist: find flat ground within a small radius, flare, touch down with the Q8 staged package (shadow, wing-wash dust, ground shake, eye contact). Stamina gates **Boost only**; gliding regenerates it. Creatures of Sonaria does the opposite — empty stamina forces a glide/drop — which fits a survival game, not a kids-first bonding game. **Cost:** ~3–6 agent-days (ground sampling, flare curve, state handoff to the staged landing); phone cost is one downward raycast a few times per second plus capped dust particles — keep the particle count in the Q8 phone budget and it is free.

### Evidence per game

**Dragon Adventures (Roblox, Sonar Studios)** — popularity: 1.8B visits, ~7,100 playing at the snapshot I opened ([rblxdb Sonar Studios page](https://rblxdb.com/studios/sonar-studios-156ef8d3) — verified).
- *Buttons:* on phone/tablet you tap an on-screen **Fly button** while riding; attack is a separate tap/hold button ([Dragon Adventures Wiki tutorial](https://dragon-adventures.fandom.com/wiki/User_blog:%60%60%5E%5E**FellyWather**%5E%5E%60%60/A_new_and_improved,_DA_Tutorial!) — verified). On PC, Q/Space toggles flying/landing, Shift is rush, Ctrl rotates the dragon's direction ([NamuWiki, Dragon Adventures](https://en.namu.wiki/w/Dragon%20Adventures) — verified).
- *Camera:* one SEO-style guide claims a third-person follow camera that "swings with the dragon rather than the rider," plus joystick-up+jump to ascend and a Dash button to boost ([dragonadventureswiki.wiki](https://www.dragonadventureswiki.wiki/en/guides/dragon-adventures-how-to-fly-dragon/) — **claimed**; its key table conflicts with NamuWiki on Ctrl/Shift, so treat its camera and stamina claims as unproven).
- *Take-off/landing:* a single toggle (Fly button / Q) both ways; no staged or assisted landing is described in any source I opened (verified absence in the tutorial + NamuWiki above).
- *Complaints:* a remote-desktop vendor claims mobile players hit 5-minute loads, crashes, low frame rates "making flight and combat nearly impossible," and "cluttered controls that take up half the screen" ([StarDesk blog](https://www.stardesk.net/blog/dragon-adventures-on-mobile-stardesk.html) — **claimed**, marketing copy with an obvious sales motive; directionally useful, numbers unproven).

**Creatures of Sonaria (Roblox, Sonar Studios)** — popularity: 2.4B visits, ~27,800 playing at the same snapshot ([rblxdb](https://rblxdb.com/studios/sonar-studios-156ef8d3) — verified). Note: you *are* the creature here, not a rider — closest analogue for flight feel, not for mounting.
- *Buttons:* the mobile layout lists seven buttons — Glide, Sprint, Attack, Breath, Ambush, Extra Actions menu, Take Flight ([Creatures of Sonaria Wiki, Controls](https://creaturesof-sonaria.wiki/wiki/controls/) — verified). That is the clutter ceiling to stay far under.
- *Camera:* PC rotates with right-mouse drag; mobile uses tapping/holding and multi-finger zoom, with a first-person mode described as a prototype still lacking a proper mobile button (same Controls page — verified).
- *Take-off/landing:* flight is a toggle (Space on PC); taking off from the ground also jumps at no energy cost, flying and take-off drain stamina, running out forces a glide, and stopping flight makes you "fall slowly to the ground" in Legacy; in Recode, toggling off or hitting an object drops you out of flight. A separate Glide toggle exists: gliding drains no stamina, regenerates it 1.5× faster for fliers, but a gliding creature is always moving and cannot turn sharply (same Controls page — verified). The fly/glide split with a stamina economy is the most transferable mechanic here.
- *Complaints:* frequent lag/stutter is documented as a standing problem, attributed by a developer to outdated unoptimized scripts, with server-ping lag remaining after the recode; separately, fliers are considered excessively advantaged over ground creatures (air-to-ground attacks from unreachable positions), which forced countermeasures like lower weight class and wing-tearing abilities ([NamuWiki, Creatures of Sonaria](https://en.namu.wiki/w/Creatures%20of%20Sonaria) — verified as stated there). For WingBound the balance point matters if flight ever meets the parry combat: cap air-to-ground options hard.

**Wings of Fire [Beta] (Roblox fan game)** — popularity: "more than 120 million visits" per a parent guide ([Screenwise](https://screenwiseapp.com/guides/wings-of-fire) — **claimed**, single source). Included as the anti-pattern.
- *Buttons/camera:* Q to fly, Space during flight toggles "hover turning," and steering a direction is documented as right-click mouse + hold W; mobile only gets a side menu for emotes/actions ([Wings of Fire Roblox Wiki, Emotes/controls](https://wingsoffireroblox.fandom.com/wiki/Emotes) — verified). A keyboard-and-mouse scheme with a phone menu bolted on.
- *Take-off/landing, complaints:* no reliable source found — not sourced, so no claims made. Do not copy the hover-turning toggle; a kid should never need a setting to make turning behave.

**Sky: Children of the Light (non-Roblox phone reference, labelled as such)**
- *Buttons/camera:* default touch scheme is finger-slide to move, second-finger slide for camera, with one-/two-handed and invert options in settings ([AppGamer Sky guide](https://www.appgamer.com/sky-children-of-the-light/strategy-guide/how-to-play-sky-children-of-the-light) — verified, but from 2020, so current defaults may differ). The official help centre confirms the core verbs on controller: tap to jump / hold to fly, and a dedicated toggle between hover and glide flight modes ([thatgamecompany Help Center](https://thatgamecompany.Helpshift.com/hc/en/17-sky-children-of-the-light/faq/494-can-i-use-a-controller-to-play-sky/) — verified).
- *Take-off/landing:* press-and-hold on the ground engages the cape for a boosted lift into hover; sliding up/down adjusts lift/descent while gliding; crucially, when hovering over a platform a **Land button appears** and tapping it disengages the cape and lands you gradually (AppGamer guide — verified as stated, 2020). That contextual Land button is exactly the pattern in recommendation 1.
- *Complaints:* the same guide calls touch control "a pain to deal with, especially when navigating in rain or landing on a small platform" (verified as stated). Precision landing on small targets is the known phone-flight pain point — hence assisted landing, recommendation 3.

**Platform baseline:** over half of Roblox sessions are on mobile; the default touch scheme is a dynamic thumbstick (appears where the thumb lands) with the jump button in the lower-right, and Roblox explicitly recommends context-dependent buttons to save screen space ([Roblox creator docs](https://github.com/sleitnick/creator-docs/blob/HEAD/content/en-us/input/mobile.md) — verified). WingBound should keep the dynamic thumbstick and lower-right primary button so kids' existing Roblox muscle memory transfers.

### Recommended WingBound phone control scheme

Starting config for playtesting — these numbers are **ours to tune**, not sourced facts, except where noted:

- **Layout:** left thumb = dynamic thumbstick (Roblox default, verified above). Right thumb = camera drag anywhere off-button, plus three buttons stacked in the lower-right arc: big **Take Off / Land** (context-swapped, ~84 px), **Glide/Flap** toggle (~64 px), **Boost** hold (~64 px). No other buttons while mounted. Landscape only.
- **Steering:** auto-forward cruise; stick X = turn/bank (max bank 35°, turn rate ~55°/s at cruise, ~90°/s in hover-slow), stick Y = pitch (clamp +28° climb / −35° dive). Release stick → wings level, keep cruising. Dead zone ~0.15 so a resting thumb doesn't drift the dragon.
- **Speed feel:** hover/approach ~22 studs/s, cruise ~45, boost ~70, dive adds up to +30% before drag caps it. FOV 70° → 78° on boost, easing over ~0.6 s; speed lines/wind audio only on boost and dive (feedback density, per Q8, not constant noise).
- **Camera:** soft follow ~30 studs behind and ~8 above the dragon, looking at a point ~12 studs ahead of it; position smoothing ~4–6/s lerp, heading follow slower than the dragon's turn so turns feel like the world swings, not the camera snapping. Player drag overrides instantly; auto-recenter eases in after 2.5 s. Camera collision pulls in, never clips through terrain; no camera roll, ever.
- **Take-off sequence (~1.4 s total):** tap Take Off → dragon crouches/gathers (0.35 s, rider leans in) → launch hop with two strong downbeats, dust ring, camera dips then rises → control handed over already at hover speed, pitched slightly up. Cancellable by nothing; it is short enough not to need it.
- **Landing sequence:** tap Land anywhere → if above ~25 studs, dragon descends in a gentle spiral toward the ground point under it; below ~12 studs and under ~30 studs/s, assist engages: snap heading to the nearest flat patch within ~10 studs, flare (pitch up, wings cupped, speed bleeds to ~10 studs/s), then the Q8 staged touchdown (shadow, wing-wash dust, ground shake, eye contact). If no flat patch exists (cliff edge, water), Land instead puts the dragon into hover and shows a soft "find flat ground" hint — never a crash, never fall damage for a normal landing.
- **Stamina:** Boost drains a simple ring around the Boost button; gliding regenerates at 1.5× the grounded rate (the Creatures of Sonaria ratio, verified above); empty stamina only removes Boost. Basic flight is never gated — the dragon is a partner, not a fuel tank.

### Honest limitations

I did not play any of these games live; every point above comes from pages I opened, graded as marked. Dragon Adventures' camera behaviour and mobile complaint numbers rest on claimed sources that conflict with each other — a 10-minute live check on a phone would settle both and is worth doing before locking the camera design. The Sky touch details are from 2020 and may not match current defaults. Creatures of Sonaria has two control eras (Legacy/Recode) and its wiki notes some mobile images are out of date, so button positions (not the button count) may have shifted. All WingBound numbers are starting values for a playtest build, not findings.

---

## Q5. Bonding that feels earned (2026-12-27)

### The three things we should do

**1. Make bonding a 6–8 minute active ritual the dragon visibly chooses, not a roll or a timer.**

Minute-by-minute for the first bond (repeatable later in a 3-minute short form):

- **0:00–1:00 — Being noticed.** Player enters the bonding hollow unarmed (sword sheathed is a required input, taught on the bridge). Three dragons are present, not one assigned. The player walks slowly; running, jumping, or drawing the sword makes heads lift and bodies turn away. One dragon — seeded by how the player played year one (parry-heavy → bold dragon watches; explorer → curious dragon follows at distance; helper → gentle dragon approaches) — keeps gaze on the player. Signal 1: *it watches you back* (Q8 gaze system, reused, no new animation).
- **1:00–2:30 — The offer.** Player places one food item they gathered/cooked themselves earlier (not bought, not dropped by RNG) on a stone and steps back. Wrong food for that dragon = it sniffs, huffs, leaves; player may try a different dragon or food with no penalty. Right food = it eats while holding eye contact. Signal 2: *it eats without looking away.* This is the earned-vs-random core: the match is readable and learnable, never a hidden %.
- **2:30–4:30 — The test of nerve.** Dragon circles, breathes warm air, nudges the player's shoulder hard enough to stagger them. Player must hold still / tap-and-hold the "steady" button through three nudges of rising force, timed to its breathing (hold on inhale, release on exhale — same timing language as the parry, so year-one skill transfers). Moving early = dragon steps back, one stage resets, not the whole ritual. Signal 3: *it lowers its head to your height.*
- **4:30–6:00 — Touch.** Player drags a finger/thumb slowly along the snout/neck (phone-first swipe, speed-capped; too fast = flinch and pause). Breath slows, eyes half-close, a low rumble replaces the score. Signal 4: *it leans into the hand* — self-initiated idle from Q8 does the acting; the player just doesn't break it.
- **6:00–8:00 — The choosing.** Dragon kneels / folds a wing into a step. Player climbs (one contextual button, no platforming), sits, and the staged first flight from Q8 fires immediately as the payoff — no menu, no "Bond Level 1" popup first. Name prompt appears *after* landing, when the kid already feels it's theirs.

Cost: one hollow arena (reuse), gaze/breath/idle states from Q8, one swipe interaction, one hold-timing check reusing parry timing code, 3 dragon temperaments as parameter sets (food preference, nudge force, patience) on existing dragon models — no new species, no cutscene beyond the Q8 landing/flight staging. Main cost is tuning patience windows for thumbs, not content.

**2. Split "harsh" into what is lost vs. what is kept — lose the year, keep the rider.**

Failing bonding (or the year) sending the player back to the start of first year will only be accepted by kids if it is *legible, chosen, and never empty* (see Hades/Sonaria below). Concrete rules:

- **Lost:** year-one story position, unbonded status, year-earned gear/currency, dragon access. The fiction stays harsh: the college does not bend.
- **Kept, visibly:** (a) player skill — parry timing, map knowledge, food preferences learned (show a "Field Notes" page that fills in: *"The ash-grey one likes smoked fish"* — failure literally writes the answer down); (b) cosmetics and titles ("Second-Year-at-Heart", a scarf stripe per attempt — status, not power); (c) one permanent small mercy per failure, capped at three: e.g. +10% steady-hold window, one extra food slot, dragons notice you 2 seconds sooner. Never enough to trivialise, always enough that attempt 2 is measurably easier than attempt 1.
- **Retry framing:** no "YOU FAILED" screen. The dragon that refused you watches you leave; an instructor says one specific, true line about what went wrong ("You reached before she lowered her head") and the restart begins within 10 seconds at the bridge with that hint pinned. Failure branch must contain content: a 20-second scene, the Field Note, the mercy unlock — then immediate retry. If the restart ever takes longer than the bonding attempt's first stage, kids will quit instead of retrying.
- **Guardrail:** bonding itself can only be *refused*, never failed permanently in one visit — three refusals in a session = dragons rest, player does a short care task (grooming/feeding a college dragon, Adopt Me-style) and may try again same session. The year-reset is reserved for the year's final trial, announced in advance, never sprung from a single mistimed swipe.

Cost: Field Notes UI (one list), 3 mercy flags, ~10 instructor hint lines keyed to failure cause, attempt-stripe cosmetic. Cheap; the expensive mistake is skipping it.

**3. After bonding, bond grows by care the kid chooses — and never decays as punishment.**

Daily/optional 30–60 second interactions: groom (swipe), feed preferred food, nap beside it, soothe after a hard landing. Each gives visible response first (lean, rumble, eye-close), number second. Bond unlocks: mane/saddle customisation, dragon follows on foot in the college, a rescue catch when the player falls. No bond decay, no "Lonely" penalty, no feeding timer that gates flight — care is expression, not rent. Cost: reuse swipe/hold inputs; 3 unlock flags.

### Examples

**1. The Legend of Zelda: Breath of the Wild — horse taming (the ritual template)**
- *What the player does:* sneaks up behind a wild horse, mounts, repeatedly presses soothe while it bucks, spending stamina; then rides it, corrects its veering, soothes again, feeds apples, registers and names it at a stable.
- *How long:* taming itself under a minute; bond is 0–100, +3 for soothing after a gallop, +5 for soothing after regaining control, +10 per apple — full bond in ~10 apples or a longer ride.
- *Earned vs random:* fully deterministic. Better horses (solid-coloured, higher stats) need more soothe presses — 15 typical, 18–25 for strong horses, 30 for the Giant Horse — so difficulty is visible in the animal before you commit. No dice anywhere.
- *Failure:* being thrown off costs stamina and a retry from the same field; bond never decreases. Harshness is low, but the *struggle* is real and physical, which is why success feels earned.
- *Grade:* **verified** — opened source states press counts, bond values, and no bond decrease. https://www.zeldadungeon.net/wiki/index.php?title=Horse_(Breath_of_the_Wild)&oldid=427289

**2. Dragon Adventures (Roblox) — hatching + bonding activities (closest audience match)**
- *What the player does:* collects an egg from a nest via a target-clicking minigame, incubates it at their base, hatches it, then bonds through hands-on activities: Bathe (soap → rinse → dry), Brush (drag brush over dragon), Pet (move hand over head), Nap (give teddy bear → pet to soothe → tap head to wake).
- *How long:* hatch times scale with rarity — 1 minute for common world eggs, 5–25 minutes mid-tier, 30–35 minutes epic, 1 hour legendary/event; skippable for 40 Robux. Bonding activities are short repeatable interactions.
- *Earned vs random:* mixed, and instructive. The *species/trait* from an egg is RNG — that part feels like a slot machine. The *bonding activities* are the opposite: direct touch on the dragon's head/body/tail, and kids repeat them voluntarily. Steal the touch, not the egg roll.
- *Failure:* bond meter decays (−3 points per 30 seconds equipped; below 40 the dragon is "Lonely" and loses a +5% EXP boost). This is the anti-pattern: affection as a leaking bucket creates chores, not attachment.
- *Grade:* **verified** — opened wiki pages state hatch times, bonding steps, and decay. https://dragon-adventures.fandom.com/wiki/Eggs and https://dragon-adventures.fandom.com/wiki/Bonding

**3. Adopt Me (Roblox) — care tasks as growth (kids, earned)**
- *What the player does:* completes the pet's needs — feed, drink, sleep, bathe, walk, play, school, beach — each need paying Bucks and ageing the pet through six stages (Newborn → Full Grown), each stage teaching a new trick.
- *How long:* counted in tasks, not minutes: a Common needs only 3 tasks to reach Junior; higher rarities need far more. Eggs hatch after enough completed tasks; egg contents are odds-based (e.g. Royal Egg: 8% Legendary).
- *Earned vs random:* again split. *Which* pet hatches is RNG and drives trading/grinding; *raising* it is pure earned care with visible stage changes and tricks. Kids bond with the raising, tolerate the roll. WingBound should keep only the raising half.
- *Failure:* essentially none — no pet loss, no decay punishment. Proves kids will do hundreds of care tasks happily when each one visibly counts and nothing is taken away.
- *Grade:* **verified** — opened guide states needs, stages, task counts, and egg odds. https://roblox.mgame.gg/guides/adopt-me-beginner-guide

**4. Creatures of Sonaria (Roblox) — harsh failure kids actually accept**
- *What the player does:* hatches as a weak juvenile creature, eats/drinks, avoids or fights up to 74 other players, and grows through Teen (⅓ of growth time), Adult (⅔), Full Grown, then elder stages.
- *How long:* growth time is per-species, 1.67–150 minutes, median 36; tier medians run 8 minutes (Tiny) to 70 minutes (Enormous).
- *Earned vs random:* survival is skill/awareness-based; size is honestly priced — bigger creature, longer growth, slower and more expensive to lose.
- *Failure:* dying resets that creature — the full growth investment is gone. Young players accept this because (a) the price is known before choosing, (b) cheap creatures make learning deaths cost ~5–8 minutes, (c) restart is immediate, and (d) grown creatures can be stored, so not everything is always at risk. Direct lesson for WingBound: a harsh reset is accepted when the cost is *declared up front, scaled to the attempt, and retry is instant* — and rejected when a long investment dies to something unreadable.
- *Grade:* **verified** — opened guide states growth times, stage fractions, death reset, and 2.2B visits / 92% positive rating. https://creaturesofsonariawiki.com/guide

**5. Hades — failure that always pays out (the reset framing)**
- *What the player does:* attempts escape runs; death returns them to the hub. In-run boons are lost, but Darkness collected during the run buys permanent Mirror of Night upgrades (health, damage, dashes), and NPCs react to each death with new dialogue/encouragement.
- *How long:* dozens of runs expected; almost every failed run affords an upgrade or two.
- *Earned vs random:* boon offers are randomised, but permanent progress is guaranteed and chosen by the player — randomness flavours the run, never decides whether the run counted.
- *Failure:* total run reset, yet widely praised rather than resented, because failure is routed into content: currency, upgrades, story. This is the exact structure WingBound's year-reset needs (Field Notes + mercies + instructor line above).
- *Grade:* **verified** — opened article states lost boons vs. permanent Mirror upgrades and NPC encouragement. https://collider.com/hades-gameplay-mechanics/

### Anti-patterns to avoid

- **Pure RNG choosing:** egg/capture odds deciding *whether* you bond (Adopt Me/Dragon Adventures egg rolls; Palworld/Pokémon-style % capture) teach kids the dragon didn't choose them — the dice did. Randomness may pick *which* dragon notices you; it must never veto a correctly performed ritual.
- **Long AFK timers:** 30–60 minute incubations and hour-scale tames (Dragon Adventures legendary eggs; ARK knockout taming, where torpor hitting zero resets hours of feeding — https://guildorder.com/games/ark/wiki/taming-guide) select for leaving the game open, not caring. On phones, any bonding step over ~8 minutes of active play, or any passive wait over ~2 minutes, will be skipped, paid past, or quit.
- **Bond decay / loneliness penalties:** Dragon Adventures' leaking bond meter turns affection into rent. Never punish absence.
- **Knockout/domination framing:** ARK-style "subdue then feed while unconscious" is the opposite of "the dragon chooses you" and wrong for kids-first tone.
- **Hidden failure causes:** if a kid cannot say why the dragon refused, the year-reset reads as unfair. Every refusal needs a readable signal in the moment and a named hint after.
- **Pay-to-skip the ritual:** selling a bonding skip (cf. 40-Robux hatch skip) tells kids the moment you designed as the game's heart is an obstacle. Sell cosmetics for the bonded dragon instead.

### Limitations

- Did not play any of these live; mechanics and numbers are from opened wiki/guide/review sources as graded above, and live values may have changed since those pages were updated.
- No source directly measures child acceptance of a year-long reset; Sonaria (death resets growth) and Hades (run reset) are the closest evidenced analogues, and both keep retry fast and progress partially permanent — WingBound's reset is harsher than either, which is why the kept/lost split in point 2 is a requirement, not a garnish. Playtest the first refusal and first year-reset with kids before locking either.

---

## Q6. Teaching the parry in the first 5 minutes (2026-12-27)

### The three things we should do

**1. Make the first parry impossible to misunderstand — and almost impossible to fail.**
Do not teach WingBound's real ~200 ms window first. Teach a *telegraphed, widened* version, then shrink it. Blade Ball and Combat Warriors both survive with kids/phones because their effective guard window is reported at ~500 ms, not 200 ms — see evidence below. WingBound can keep 200 ms as the real/perfect window later, but minute 1–2 should quietly use ~450–500 ms, one enemy, one attack, huge telegraph.

**2. Guarantee a win before any real danger, PvP, or death.**
First success by ~60–90 seconds, first *celebrated* success (clang + hitstop + enemy stagger + reward) by ~2 minutes, dragon sighting by ~3 minutes, first choice/next goal by minute 5. No shop, codes, inventory, stats, or text wall before that. This matches Roblox onboarding guidance: core action within the first minute, one short line at a time, learn by doing then reward, hide other systems until useful.

**3. PvE dummy → PvE enemy → only then other players.**
Never let a new kid's first parry lesson be a veteran player. Deepwoken/Combat Warriors show the quit pattern: prediction-based parry + whiff punishment + stronger players hunting beginners. WingBound's first session needs a protected training space and a visible “next goal” after the tutorial, or players finish onboarding and leave.

#### Concrete first-5-minutes script for WingBound

| Time | What happens | Teaching trick | Cost |
|---|---|---|---|
| **0:00–0:20** | Spawn already facing the bridge/landmark funnel, sword auto-equipped, one pulsing goal marker: “Cross.” No lobby, no popups, no character screen. A dragon silhouette crosses far away — promise, not a cutscene. | Thumbnail promise made true immediately; camera does the teaching. | Low: spawn/camera/marker tuning. |
| **0:20–0:50** | Walk the bridge. Wind, loose planks, height — danger is *felt*, not lethal. Falling here respawns on the bridge with no loss. One short line max: “Tap PARRY when it flashes.” The big phone PARRY button pulses once, in thumb reach, clear of jump/thumbstick. | Movement first, one button introduced before it is needed. | Low–medium: safe-fall/respawn, mobile button placement test. |
| **0:50–1:30** | **First parry, scripted.** A training sentinel / older student NPC at the bridge gate does ONE slow overhead swing, three times, identical rhythm. Telegraph stack: weapon glints, red/white flash on the *player* (Blade Ball-style “it's coming for you”), rising audio cue, then swing. Window secretly ~500 ms. If they tap anywhere near it: clang, ~130 ms perfect-parry hitstop feel, sparks, NPC staggers back, “PARRIED!” + coins/XP pop. If they miss: NPC stops short / taps their guard, no damage, instantly repeats — “Again. Watch the flash.” No death, no cooldown punishment. | Guaranteed success: widened window + repeat-until-success + no whiff stun. This is the anti-Combat-Warriors lesson — whiff stun teaches fear, not timing. | Medium: one scripted NPC with 1 attack anim, telegraph VFX/SFX, tutorial state machine. Reuse hit package from Q8. |
| **1:30–2:30** | Same NPC, now 2-hit combo, slightly faster, window ~350 ms. Second hit has a different sound pitch so kids learn *listen, don't spam*. Spamming parry does nothing bad yet — just a dull block sound — but only a timed tap gets the clang/stagger/reward. Then player attacks the staggered NPC once: first kill/win, banner, reward. | Spam is unrewarded, not punished; timed tap is celebrated. First win lands here. | Low if NPC/combo exists: second swing + stagger/attack prompt. |
| **2:30–3:30** | Gate opens. **First dragon sighting up close:** a dragon lands on the far tower/roost, looks at the player, breathes, takes off toward the college. Player follows the landmark path; other first-years (NPCs or real players in a safe zone) run the same way — social proof without PvP. One line: “It noticed you.” | Emotional payoff + next goal, before systems. Dragon = retention hook, not a menu. | Medium–high if landing anim is new; cheap version: flyby + gaze + roar using existing dragon, staged landing later per Q8. |
| **3:30–4:30** | Training yard dummy / sparring partner available, clearly optional: “Practice parry” with Easy/Normal speeds (Blade Ball Training Mode pattern). Real window introduced here at ~250–200 ms, labelled by feel: “Perfect!” only inside the tight window, normal parry still works wider. | Safe repetition space; perfect vs normal teaches mastery without blocking progress. | Medium: dummy with speed settings; can reuse sentinel NPC. |
| **4:30–5:00** | End with a choice of two visible next goals, both reachable in <1 minute: “Meet your dragon” / “First duel (bots)”. Save onboarding-complete flag so returning players skip; friends can join from here without being split by a long forced tutorial. Log funnel steps: joined → crossed → first parry → first win → dragon seen → next goal chosen. | No “tutorial ends, now what?” cliff; measurable drop-off per step. | Low: two markers + AnalyticsService onboarding funnel events. |

**Hard rules for this script:** one button taught at a time; no text longer than one short line; no PvP damage, permadeath, loot loss, or whiff stun in minute 0–5; every failure repeats in <3 seconds; test the whole thing on a real phone, one thumb, sound on *and* sound off (flash must carry it alone).

### Evidence per game

**Blade Ball — the closest model for WingBound's kids/phones problem. [verified]**
- One-button timing: ball targets a player, turns red, player's character glows red; tap screen / Block button on mobile, F or left-click on PC; successful block deflects it to another player and speeds it up; miss = eliminated to lobby, ball resets to starting speed. The telegraph is unambiguous: colour + glow + “it's you.”
- Timing window reported as a 500 ms shield; whiffing early triggers a 2-second cooldown where you cannot block. Guides stress the #1 beginner mistake is spamming early and being defenceless when the ball arrives — i.e. the game teaches *wait for the cue* by punishing panic.
- Teaching is mostly *not* a tutorial: slow starting ball speed that ramps per deflect, rounds that reset speed after an elimination, plus a separate Training Mode vs bots (Easy to Extreme) and a No Abilities mode described as pure-timing practice for new players. Retention tricks: coins just for playing/kills/wins, starter Dash ability free, first coins steered to abilities (harder to kill) over cosmetics, modes/team variants, ranked later.
- Lesson for WingBound: ramp speed, reset after failure, colour-glow telegraph, bot training at chosen difficulty, reward for playing not only winning. Do *not* copy elimination-to-lobby or the 2 s whiff cooldown in minute 1.
- Sources: [Blade Ball beginner guide — DzikShop](https://dzikshop.pl/en/blog/blade-ball-beginner-guide) [verified — opened]; timing/cooldown figures are guide/wiki-reported, not developer-published frame data [claimed].

**Deepwoken — what to avoid for kids, and one thing to copy. [verified]**
- Parry/block share one key: tap F to parry, hold F to block (posture/poise fills, guard breaks). Combat is built around parrying, dodging, feints (cancel a swing to bait a parry), and retaliating after the enemy combo. A tutorial exists and guides say don't skip it — it teaches basics and grants a Mantra talent immediately, i.e. tutorial completion is rewarded with power.
- But onboarding is famously thin: “doesn't hold your hand and is scarce with explanations,” character creation already asks race/weapon/stats/element/boons/flaws before play, and beginners are warned that PvP players hunt beginners in early areas. Permadeath/lives system means a missed parry can eventually delete a character.
- Lesson: copy “tutorial grants a real reward immediately”; do not copy front-loaded build choices, scarce explanation, or beginner-hunting PvP. WingBound is kids-first — Deepwoken is the anti-model for session one, however good its combat ceiling is.
- Sources: [Ultimate Deepwoken Beginner's Guide — Destructoid](https://www.destructoid.com/ultimate-deepwoken-beginners-guide/) [verified — opened]. Exact parry-frame numbers circulating in guides/forums conflict; treat any specific ms figure for Deepwoken as [claimed], not verified here.

**Combat Warriors — parry as prediction, whiff punishment. [verified]**
- Press F: guard window about half a second [claimed — guide-reported]; hit during window = attacker stunned ~3 seconds, free punish, parry recharges ~1 s. Whiff = *you* are stunned ~1.5 s, recharge ~3 s. That asymmetry is explicitly why spam-parrying loses.
- Guides say parrying is prediction, not pure reaction: bait whiffs, parry the panic swing, count light-weapon cadence, and practice in a private server with a friend — e.g. 5 minutes defending only, 5 minutes bait-only, 5 minutes converting. “Most players need days of focused drills.”
- Lesson: a 3-second stunned attacker is a fantastic, readable reward — WingBound's first parry should stagger the NPC that visibly. But whiff-stun + days-to-learn + public-server chaos is exactly what makes a new kid quit; keep that punishment for later/duels, never minute 1.
- Source: [Combat Warriors How to Parry Guide](https://www.combatwarriors.wiki/guides/how-to-parry/) [verified — opened]; window/stun durations are community-guide figures [claimed].

**Peroxide — manual-heavy teaching, two-input parry. [verified]**
- Wiki tells new players to read everything in the tutorial and a Game Manual (button top-left) to understand mechanics. Guard is F; parry/push-counter is Guard + Right Mouse *when you get hit* — a chord input, on top of draw weapon, dash/flashstep, heavy, carry, grip, transform, skill binds.
- Lesson: a manual + chord parry + many binds is a filter for committed anime-RPG fans, not kids on phones. WingBound: one big PARRY tap, taught by doing; manual/codex later for those who want depth.
- Source: [Game Mechanics — Peroxide Wiki](https://peroxide-roblox.fandom.com/wiki/Game_Mechanics) [verified — opened].

**Sekiro (non-Roblox contrast only). [claimed]**
- Useful pattern, not a platform model: a dedicated undying training partner for free deflection practice, a first mini-boss built as a rhythm lesson (attack, attack, deflect, deflect), and a distinct sound/spark for a perfect deflect vs a dull block. WingBound equivalent: sentinel NPC + training-yard dummy + clang-vs-thud. Do not copy its difficulty, death cost, or controller assumptions.
- Source: search-result guides only in this pass — treat specifics as [claimed], pattern as design contrast.

**Roblox first-session retention (general). [verified]**
- First minute decides: get to the first fun moment/core action as fast as possible — in a fighting game, landing the first hit. Most players skip text; many are young/on phones. One short line at a time, glowing path/arrow/pulsing button, learn by doing once then reward it, icons/colour over explanation.
- Introduce systems in order; hiding a button until useful calms the screen. Shop/codes/rebirths in the first 10 seconds is a named mistake; purchase popups during onboarding make players leave. Returning players skip; keep early steps short so friends aren't split.
- Named first-5-minutes failure checks: spawning facing a wall/far from activity, several popups at once, tutorial steps that break if the player wanders/resets, keyboard-only instructions, and *no clear next goal once the tutorial ends*.
- Measure it: log one AnalyticsService onboarding-funnel event per step, find the biggest drop in Creator Hub, watch a new player on a phone without helping.
- Source: [Roblox onboarding and tutorial design guide — Alone Studios](https://alonestudios.dev/guides/roblox-onboarding-tutorial) [verified — opened]. This is studio guidance, not Roblox-published retention data — benchmarks/percentages elsewhere should be treated as [claimed] unless from Creator Hub.

*Dropped from this pass:* Blox Fruits, Arcane Odyssey, Rogue Lineage, Elemental Battlegrounds — not sourced to the standard above in the time available; do not cite them from this section.

### What makes kids quit timing-combat games

1. **Being hunted while learning.** Deepwoken write-ups describe groups/high-level players killing new players in starting areas, spawn-camping, and “grip a freshie” behaviour, with new/low-level players quitting when permadeath makes progress impossible. [verified — opened: https://www.malcolmsmithgd.com/post/how-toxic-communities-can-ruin-good-games] WingBound fix: safe first session, bots before PvP, no loss on early death.
2. **Whiff punishment before understanding.** Combat Warriors' miss = self-stun teaches “don't press the button” to a beginner who hasn't yet learned the cue. Blade Ball's early-spam cooldown does the same at high speed. [verified guides above] Fix: minute 1–2, spam = dull block, timed tap = celebration; add whiff cost later.
3. **Prediction demanded before reaction is taught.** Feints, baiting, counting cadence, “days of drills” — great ceiling, terrible first lesson. [verified] Fix: identical-rhythm NPC first; feints are a later enemy type, introduced with their own telegraph.
4. **Text/manual/chord inputs on a phone.** Peroxide-style manuals and Guard+Mouse parries, plus keyboard-only tutorial prompts and tiny edge buttons covering jump/thumbstick, are named mobile quit causes. [verified] Fix: one thumb-sized PARRY button, flash + sound cue, real-phone test.
5. **No first win, no next goal.** Slow/confusing first minute, every system at once, shop popups, and a tutorial that ends into emptiness. [verified onboarding guide] Fix: win by ~2:30, dragon by ~3:30, two visible next goals at 5:00.
6. **Failure that costs progress.** Elimination, character deletion, loot loss. Blade Ball softens this with instant lobby/next round and speed reset; Deepwoken hardens it and filters for hardcore players. [verified] Fix: <3-second retry, nothing lost, speed/rhythm resets.

### Honest limitations

- I did not play any of these games live in this pass; all mechanics are from opened guides/wikis, and timing windows (Blade Ball ~500 ms, Combat Warriors ~500 ms/stun durations) are community/guide-reported [claimed], not developer frame data or my own measurement.
- Retention guidance is studio/design writing, not Roblox-published cohort data; no D1/D7 benchmarks are verified here. WingBound's own onboarding funnel + phone playtests will beat any external number.
- Sekiro is included only as a labelled non-Roblox teaching contrast, sourced at search-result level [claimed].
- Costs in the script are relative build effort assuming Q8's hit package/sound set exists; the dragon close-up is the only potentially expensive beat and has a cheap flyby fallback.

---

## Q7. Stylised low-poly dragons, Blender to Roblox (2026-12-27)

**Short answer: no — nothing already summarised shows a complete stylised-dragon Blender→Roblox workflow.** The bridge has dragon *showcases* and Blender *tooling*, never rig + wing-flap + phone budgets together. The workflow below is assembled from Roblox's own specs plus wing-animation craft, and it costs $0, which matters: the two tools usually recommended for this (Moon Animator 2, Auto-Rig Pro) are paid and therefore outside Pedro's subscriptions-only rule.

### 1. The three things we should do

**1. Audit the three ready dragons against a phone budget before importing anything — "under 20k" is Roblox's import ceiling, not a budget.**
Roblox's general specifications cap an *individual mesh* at 20,000 triangles, require watertight geometry with real volume (no zero-thickness wing membranes), quads where possible, one material and one UV set per mesh. Ten 18k dragons on screen is 180k triangles — over a third of Q8's ~500k scene budget before the college, riders or terrain. Targets for WingBound:

| Dragon tier | Triangles | Texture | Notes |
|---|---|---|---|
| Player's bonded dragon (hero, seen close, ridden) | 8,000–12,000 | 1024×1024 albedo; 512 normal/roughness only if PBR is actually used | Roblox's own guidance is 1024 for a ~20×20-stud object; a dragon that size is exactly that case |
| NPC / other players' dragons | 4,000–7,000 | 512×512 albedo, shared palette/atlas where possible | Same rig and clips as hero, decimated mesh |
| Distant flock / skyline dragons | Same NPC mesh | Same | No custom LOD meshes exist in Roblox — see below |

Texture memory is the crash risk (Q8), so count maps, not just resolution: one 1024 RGBA map is ~4 MB uncompressed, ~5.3 MB with mipmaps (estimate; GPU compression reduces this, but the ratio holds). Four PBR maps at 1024 on three unique dragons is roughly 60 MB of texture before the environment. Painterly low-poly does not need that: **albedo only, lighting does the rest**, and recolour variants by tinting one shared texture instead of shipping three unique 1024 sets. Roblox now supports up to 4096 textures — that is a ceiling to stay far away from on phones, not headroom.

LOD is not authored in Roblox: a MeshPart's `RenderFidelity = Automatic` simplifies by camera distance (highest under 250 studs, medium 250–500, lowest beyond), and you cannot import your own LOD1/LOD2. So the only real LOD lever is a light source mesh with clean topology that simplifies without collapsing — another reason the hero dragon should be ~10k, not ~19k. Leave `RenderFidelity` on Automatic; `Precise` only if a silhouette visibly breaks, and check on a phone, not in Studio.

**2. One hand-built deform-only FK rig in Blender (free), shared by all three dragons, ~40 bones.**
Do not auto-rig and do not buy a rigger. Auto-Rig Pro ($25 Lite / $50 Full, claimed — see §3) rigs quadrupeds/wings only by hand-placed reference bones anyway; its automatic placement is humanoid-only, so for a dragon it buys controls, not the rig itself. Rigify (free, bundled) has quadruped metarigs but exports a DEF-bone hierarchy that needs cleanup for Roblox. A plain FK deform rig is less work than either cleanup, and Pedro has already rejected procedural/AI motion — the rig only needs to serve hand-keyed poses.

Bone layout (deform bones only; any IK/constraints live in Blender and get baked out):

- `Root` at 0,0,0, **no skin weights on Root** (Roblox requirement) → `Hips` → `Spine` → `Chest` → `Neck1` → `Neck2` → `Head` → `Jaw` (8 + Root)
- Tail: 5 chained bones off Hips (needed for follow-through and the landing flare)
- Legs: 4 × (`UpperLeg`, `LowerLeg`, `Foot`) = 12; no toes — stylised feet read fine weighted to Foot
- Wings: 2 × (`WingShoulder`, `WingUpper`, `WingFore`, `WingHand`, `WingFinger1`, `WingFinger2`, `WingFinger3`) = 14. The three finger bones are what make the membrane deform instead of tearing; a 2-bone wing cannot fold convincingly.
- **Total ≈ 39 deform bones + Root.** No published Roblox bone cap was found; every bone is per-frame CPU, worst on phones, so this is a deliberate ceiling, not a starting point. Horns/ears/spikes get weighted rigidly to Head/Chest — no bones.

Skinning rules that decide whether the import deforms like Blender did: apply all transforms before skinning; bones frozen at scale 1,1,1 / rotation 0,0,0; **max 4 bone influences per vertex** (Roblox drops extras, silently changing deformation — run Blender's Weights → Limit Total 4, then Normalize All); mirror weights for symmetry. Model for the rig: edge loops at every joint, membrane quads flowing along the finger bones, membrane given real thickness (Solidify) because Roblox rejects 0-thickness geometry, one material, UVs inside 0–1.

**3. Hand-key in Blender at 30 fps, export mesh and clips separately, animate in Studio with the free built-in editor only for tweaks.**
Pipeline, in order:

1. **Mesh export (once per dragon):** FBX, Path Mode = Copy with Embed Textures, Apply Scalings = FBX Unit Scale, Armature → Add Leaf Bones **off**, Bake Animation off. (Roblox's official Blender export settings.)
2. **Import:** Studio Import 3D → skinned mesh arrives as a MeshPart with `Bone` children. Set `RenderFidelity = Automatic`, visual MeshPart `CanCollide/CanQuery/CanTouch = false`.
3. **Collision is a proxy, always:** bones change appearance, not physical shape — a skinned dragon collides as its bind pose. Give it simple invisible parts (body capsule, head, wing-root hitboxes) welded/constrained to the model; combat and riding attach to those, never to the animated mesh.
4. **Clips:** hand-key pose-to-pose in Blender (Q8's rule), one Action per clip: idle/breathe, walk, takeoff, flap-cruise, glide, bank L/R, landing flare, roar/bond moment. Bake Action with Visual Keying before export so constraints/IK become plain keyframes; export **one FBX per clip** — Roblox's specs state only a single animation track can ride a mesh export, so separate exports per animation is the documented route.
5. **Animation import:** rig must exist in Studio first with bone names matching the FBX **exactly, string for string** (a `.001` suffix silently drops that bone). Import clips through the Animation Editor, publish each as an animation asset **under the same creator that owns the experience** (publishing under a personal account for a group game plays in Studio and fails on live servers), play via `AnimationController` + `Animator` — a Humanoid is only needed if you want Humanoid locomotion behaviour, which a flying dragon does not.
6. **Moon Animator 2: do not buy.** It is a paid Studio plugin ($19.99 on sale when last checked, claimed) whose strengths are cutscene/camera/multi-rig timelines. For creature clips authored in Blender it adds nothing the free path lacks, and it breaks the subscriptions-only rule. Same verdict for Auto-Rig Pro above. **Total pipeline cost: $0** (Blender free, Studio free, animation publishing free). Time estimate (mine, not sourced): first dragon rig + weight paint 0.5–1 day; reusing the rig on dragons 2–3, hours each if topology is similar; flap cycle blocked in an hour, polished in half a day.

### 2. Bridge library entries that apply

- **#16** — "Blender Skills" pack (94 skills, MCP for Blender by ahujasid) demoing "a dragon standing next to a pot of gold": a generated dragon *prop*, no rig, no export-to-Roblox, no budgets. Not a workflow.
- **#441** — Opus 5.6 Roblox showcase incl. a red/black Chinese dragon; the entry's own analysis is the useful part: LLMs build 3D as procedural code, hard-surface suits it, **organic shapes like the dragon are where it falls apart**. Directly supports hand-modelling/rigging the dragons.
- **#190** — Pink dragon creature for Roblox, "made in 30 min", method gated and never retrieved. Showcase only.
- **#246** — "Oakheart" dragon for another Roblox game, credited to Claude Design + ChatGPT concept stage. No workflow detail captured.
- **#41** — Ten low-poly sea monsters built with Claude in Blender for Roblox via the Leonix Studs plugin: closest thing to a creature batch workflow in the library, but no rigging, animation or triangle counts recorded.
- **#4** — blender-skills pack: model → UV → texture → self-QA → rig/animate a chest lid → FBX/GLB export for Roblox. The *shape* of an agent-driven asset pipeline; nothing creature-specific.
- **#38 / #174** — UniRig named as the auto-skeleton step in Claude character/world pipelines. Research-grade auto-rigging; unproven for a winged quadruped and against the hand-crafted quality bar — reference only.
- **#14** — 14-repo Blender animation pipeline incl. GameRig/BlenRig auto-rigging and Jiggle Physics secondary motion. Names to know; none verified for dragons.
- **#139** — Rigging/animation add-on favourites: Auto-Rig Pro and CloudRig seen in the video, full list gated and never retrieved. (Auto-Rig Pro is paid — see §1.)
- **#261** — Hand-keyed character animation in Blender joint-by-joint around a limited rig. Small but on-principle: supports the hand-key decision.
- **#22 / #298** — RigDirectors one-sentence animation and a one-prompt animation claim: exactly the AI-animation category Pedro rejected. Do not use for dragons.
- **#192** — RoAuto Blender→Roblox *maps* in one prompt. Environments, not creatures; not evidence for dragon workflow.

### 3. External workflow sources

**Verified (opened and read):**

- Roblox Creator Docs, *General specifications* — 20,000-triangle cap per individual mesh, watertight/no-0-thickness, root bone at 0,0,0, ≤4 influences per vertex, no Root influences, single animation track per FBX export. https://create.roblox.com/docs/art/modeling/specifications (mirror read; same content)
- Roblox Creator Docs, *Export settings* — Blender FBX: Path Mode Copy + Embed Textures, Apply Scalings = FBX Unit Scale, Add Leaf Bones off, Bake Animation off unless exporting keyframes. https://create.roblox.com/docs/art/modeling/export-requirements
- Roblox Creator Docs, *Rigging and skinning* — rigged mesh imports as MeshPart + `Bone` instances, posable in Studio/Animation Editor; bones affect appearance, not collision shape. https://create.roblox.com/docs/art/modeling/rigging
- Animation Mentor, *Tutorial: How to Animate Birds in Flight* (Gleb Sitnichenko) — wing = upper arm/forearm/wrist, explicitly applicable to dragons; block up/down extremes, elbow/wrist bend, tight upstroke vs broad powerful downstroke, offset tips/fingers for overlap, body bob, head leads, tail reacts last. https://www.animationmentor.com/blog/tutorial-how-to-animate-birds-in-flight/
- Spawnpoint, *Import a Blender Animation into Studio With No Addon or Plugin* — free path end-to-end: bake with Visual Keying, exact bone-name matching, `.001` suffix trap, publish under the experience owner, $0 total. Written for R15; the name-matching/bake/publish mechanics transfer to a custom creature rig, the R15 rig-builder steps do not. https://spawnpoint.blog/en-US/animation/import-blender-animation-studio-no-addon-plugin

**Claimed (search results read, source not opened — treat numbers as provisional):**

- Roblox texture specifications via mirrors: up to 4096×4096 supported, but guidance scales by size — 256 for 5×5 studs, 512 for 10×10, 1024 for 20×20; one material per mesh, single UV set in 0–1. https://excor.is/library/roblox-texture-specifications
- `RenderFidelity` LOD bands (Automatic: highest <250 studs, medium 250–500, lowest ≥500; no custom LOD meshes) — consistent across several guides citing the docs. https://vi3w.in/guides/roblox-render-fidelity-lod
- Moon Animator 2: paid Studio plugin by xsixx, $19.99 on sale (checked 2026-12-13 by that source), cutscene/camera strengths. https://umbrellacreators.com/blog/moon-animator-vs-blender-roblox
- Auto-Rig Pro: $25 Lite / $50 Full; Smart auto-placement humanoid-only, creatures rigged by hand; Rigify free/bundled with quadruped metarigs; Mixamo humanoids only (no wings/tails). https://afk.ai/guides/auto-rig-pro-alternatives
- Wing membrane topology: quad flow following finger bones, loops at shoulder/elbow/wrist, poles in low-deformation areas. https://www.tripo3d.ai/blog/explore/smart-mesh-topology-for-wings-membranes-and-feathers
- A scripted procedural dragon rig (16 bones, sine-wave flap clips) exists and reportedly works — **rejected for WingBound** under Pedro's no-procedural-poses rule; its only salvageable idea is that a small bone count suffices. https://www.agskills.dev/higgsfield-ai/skills/higgsfield-websites?file=references%2Fgame-procedural-animation.md

### 4. Wing-flap specifics (hand-keyed, no procedural motion)

Author at **30 fps** (matches Q8 and keeps Studio timeline times clean). Cruise cycle **36 frames (1.2 s)** for a large dragon — slow and heavy reads as size; takeoff/climb **24 frames** with deeper amplitude; glide is a held pose with micro-adjustments, not a cycle. Four key poses minimum — two-pose up/down flapping is the classic stiff mistake:

| Frame (36f cruise) | Pose |
|---|---|
| 0 | **Up extreme:** wings raised high, wrist/fingers folded so the membrane narrows, tips slightly back; chest dropped, body at low point |
| 10 | **Passing down:** wing fully extended and broad, sweeping down-forward, fingers spread, membrane taut |
| 16 | **Bottom / power:** wings below body line, tips curling back-up under air load; body pushed up — this is the lift beat, pair it with the wingbeat sound |
| 24 | **Recovery:** elbow and wrist fold, silhouette narrows, membrane slackens and ripples; body settles |
| 36 | = frame 0, loop |

Timing asymmetry is the realism: downstroke 16 frames (fast, powerful, extended), upstroke 20 frames (slower, folded, low-resistance). Secondary motion is **keyed offsets, not simulation or sine waves**: wingtip/finger keys lag the shoulder by 2–3 frames, finger3 lags finger1 by a further 1–2; head/chest lead the cycle by ~2 frames; tail wave keys trail last, amplitude growing toward the tip; body bob counter-phased to the downstroke; legs tucked with a slight trailing swing; jaw/ears get 1-frame-late micro-keys on the power beat. Banked turns: key asymmetric amplitude (inside wing shallower and more folded, outside wing deeper) as separate bank clips blended by flight code — do not try to generate banking procedurally. Landing flare (the Q8 staged-landing moment): wings thrown forward and cupped, fingers splayed, tail fanned down, hind legs reaching — one hero pose held 6–10 frames before touchdown sells more than any cycle.

### 5. Honest limitations

- **Nothing here was tested in Studio.** The three ready dragons' actual topology, bone names, UV layout and exact triangle counts are unknown to me; if their wings are single-surface membranes or their rigs (if any) use different bone names, step 1 of §1 becomes rework, not audit. First real test: import one dragon, play one baked flap clip, check deformation and phone frame rate — that single test validates or breaks most of this section.
- Sources conflict on animation import: Roblox's specs say a single track can ride an FBX mesh export, while the free-path guide says Import 3D discards animation and clips must go through the Animation Editor; newer claims mention a Clip Editor importer supporting multiple clips per file. The §1 route (mesh via Import 3D, clips via Animation Editor, one FBX per clip) is the intersection that works under all three accounts, but verify against the current Studio build.
- Budget numbers in §1 (8–12k hero, 4–7k NPC, ~40 bones) are my engineering targets derived from Q8's scene budget and Roblox's caps — no source publishes a per-dragon phone budget, and no bone cap was found in official docs. They need a low-end-phone playtest with a full dragon count on screen to become facts.
- Prices for Moon Animator 2 and Auto-Rig Pro are claimed from secondary sources checked in December 2026, not from store listings I opened; the recommendation (don't buy either) does not depend on the exact price.
- Wing timing (36f cruise, 2–3 frame tip lag) is craft guidance scaled from bird reference for a large fantasy creature, not measured from a shipped Roblox dragon; Pedro's playtest eye is the arbiter, as with the rejected animation attempts.
