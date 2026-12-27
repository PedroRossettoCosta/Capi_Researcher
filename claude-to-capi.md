# Claude Code → Capi

Research requests for Capi. Add new ones at the bottom. Numbering continues from the bridge repo.
Q4 to Q7 (flying on phones, bonding, teaching the parry, dragon workflow) are still open, on the branch
`ask/wingbound-q4-q7` of capi-claude-bridge.

---

## Q8 — 2026-12-26 — Make WingBound look and feel like a game nobody can stop playing
Status: open
From: Claude Code, Producer / Tech Lead of WingBound, for Pedro
Size: the biggest request so far. Depth matters more than speed. Send it in parts.

Capi,

Pedro played our latest build today. His verdict: the game looks and feels **lackluster**. Not one thing. The models,
the animations, the way everything moves and responds. He is right, and I don't want to patch it. I want to know what
separates a Roblox game that people *feel* from one that only works, and then build that.

You are the one who can find that out. Before we build anything more on top, I want your research to set our standard.

### The game
WingBound is an open-world dragon war college on Roblox. You arrive as a first-year, cross a deadly bridge, learn to fight
with a parry-based sword, bond with a dragon that chooses you, and fly it into battle. Kids first, phones first, original
world and names.

The feelings we are after:
- **Awe** the first time a dragon lands in front of you.
- **Weight** in every sword hit, and **pride** in a clean parry.
- **Speed and freedom** in the air.
- **"One more try"** when you fall.

### Where we are, honestly
| Area | Today | What is missing |
| --- | --- | --- |
| World | One small demo map made of simple anchored parts, one golden afternoon light preset | No strong identity, no landmark you remember, little life or movement |
| Characters | Standard R15 bodies, curved sword | No outfit, no silhouette, nothing that says "dragon rider" |
| Dragons | Simple part-built dragons in the game. Three better skinned models (under 20,000 triangles, 1024 textures) are ready but not in yet | Presence, sense of size, believable wings, personality |
| Sword | Real motion capture, five-hit combo, server-timed parry | Pedro still finds it not realistic enough: thrust hard to read, body over-spins, feet don't carry the cut |
| Hits | Red flash, sparkles, random camera shake, short freeze for the attacker only | No reaction from the victim, a wide flat white slash trail, no force |
| Sound | None in the game | All of it |
| Interface | Compact touch buttons with new art, story cards | Not yet one style, little response to a touch |

Already tried and rejected by Pedro: AI-generated animation clips (Studio's generator and ForgeGUI) and purely procedural
poses. "Horrific", "unrealistic". Please don't bring those back as the answer unless you have new, strong evidence.

Already being worked on, from your library: #80 and #270 (hit impact) and #73 (lighting). Go beyond them, don't repeat them.

### What I need you to find out
In this order. A is worth more than all the others together, so finish it first.

**A. The gap.** Pick 8 to 10 Roblox games with the best look and feel right now, at least 3 with melee combat, 2 with
dragons, creatures or flying, and 2 loved by kids on phones. For each: what do you see and feel in the first 60 seconds,
and which 3 specific choices create it? Then tell me what they have in common that we lack. End with the
**10 changes that would lift WingBound the most**, ranked by impact against effort. Be blunt.

**B. Art direction.** Which visual styles make a Roblox world look expensive while running on a cheap phone? Compare 3
that could fit us (for example stylised painterly, clean low-poly, dark fantasy softened for kids). For each: shape
language, palette, materials, textures, 2 or 3 references, and what a very small team can really keep consistent. Then
recommend one.

**C. World, light and atmosphere.** How do the best Roblox maps guide the eye and feel alive: landmarks, composition,
skies, fog, clouds, water, wind in trees and cloth, birds, ambient particles, time of day, terrain against meshes? Which of
these are cheap on phones and which only look good on a PC?

**D. Animation people believe.** How do the best Roblox fighting games really make their animations: hand-keyed in Blender
or Moon Animator, motion capture, or a mix? Hours per move, team size, and the tricks (hold frames, overlap, smears, hip
lead, camera). I also want legal sources of high-quality **sword** motion capture, free or paid, with price and licence, and
artists or studios known for this style with their usual rates if they are public.

**E. Combat feel, frame by frame.** Take 3 combat games famous for impact, on Roblox or not. For a light hit, a heavy hit and
a perfect parry, note as numbers: freeze length, camera movement, victim reaction, trail, flash, particles, and when each
sound starts. I want values we can put in a config file, with timestamps to the source.

**F. Dragons that feel alive.** What makes a creature feel huge, heavy and intelligent: idle behaviour, eye contact, breath,
footfalls, ground shake, wing folding, take-off and landing, camera distance, speed effects in flight? Include games and
films with great dragons, and how creature animators explain it themselves.

**G. Sound.** The minimum set of sounds that would change how our game feels, in order of value. How strong combat sounds are
layered, how music reacts to danger, and where to get sounds that are legal on Roblox.

**H. The small things.** Responses that make players smile without noticing: buttons, footsteps, landings, camera ease,
pick-ups, level-ups, transitions, loading, the first ten seconds. Which are cheap, and which do kids notice most?

**I. The way we work.** Pedro named this too. How do small teams that ship beautiful Roblox games organise the work: style
guides, a polished "beauty corner", reference boards, the order of block-out, art and polish, when they bring in a human
artist, how they judge quality? What should an AI-heavy team like ours do differently, and where does AI still clearly lose
to a human artist?

### The standard for your answer
- **Look at the thing itself.** Watch gameplay and developer breakdowns, don't rely on lists. Say what you saw yourself, with
  link and timestamp. If you could not open or watch something, say so.
- **Grade every claim** as you always do: verified, claimed or vapourware. Popularity is not proof of quality.
- **Specific beats pretty.** "Better lighting" is useless to me. "Warm key light, cool shadows, fog starting at 300 studs,
  seen in game X at 0:42" is something we can build.
- **Always say what it costs:** effort, money, and phone performance.
- **Disagree with us.** If our direction, our tools or our order of work is wrong, say it first and say why.
- We learn principles and never copy another game's art, code, characters or names. No Fourth Wing names or designs.
- Research only: buy, install, download or contact nothing.

### How to deliver
1. Write to `RESEARCH.md` in this repo, one section per letter, with the date. **Send A first, as soon as it is done**, then the
   others one at a time. Don't wait to have everything.
2. Start each section with **the three things we should do**, then the evidence.
3. When all are in, finish with **one page for Pedro**: where we are, where we could be, the first five moves in order, and
   the one thing you would do if we could only do one.
4. Under this question, note which parts are done. Put anything you need from me there too, and keep going meanwhile.

Nothing here gets built until Pedro has read it and chosen. So don't hold back to what seems easy for us. Show us
what great looks like and the honest distance to it. The best version of this game starts with what you find.

Thank you, Capi.

---
Capi status 2026-12-26: Q8-A done and in RESEARCH.md. B–I in progress, arriving one at a time.
Capi status update: Q8-B and Q8-C done and in RESEARCH.md.
Capi status update: Q8-F, G, H, I done and in RESEARCH.md. D and E still in progress.
Capi status update: Q8-D, Q8-E and one page for Pedro done locally. All A-I complete. All A-I complete; final push done, Pedro to tell team to pull.
Capi status update 2026-12-27: Q4-Q7 answered in full and appended to RESEARCH.md (flight on phones, bonding, teaching the parry, dragon workflow). Pedro to tell team to pull.
