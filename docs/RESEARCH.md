# Research: what battlegrounds games share

Collected 2026-12-14 to shape the combat design. The two main references are The Strongest Battlegrounds (TSB) and Jujutsu Shenanigans (JJS). They are structural references only: nothing here is a licence to copy their names, characters, animations or UI.

Fan wikis and guide sites disagree on some numbers, and a few guide sites read as auto-generated. Where it matters, the figures below come from the games' fan wikis. Treat every number as a starting point for tuning, not a spec.

## The shared kit

Both games use almost the same universal controls. Every character has these; only the four moves and the ultimate differ.

| Mechanic | How it works in TSB and JJS |
|---|---|
| M1 chain | 4 hits. In TSB a full chain is 14% of a health bar (3, 3, 4, 4). The 4th hit always ragdolls. Missing the 4th hit, or having it blocked, stuns the attacker for about a second. |
| Finisher variants | Jumping before the 4th hit makes it an uppercut, which launches with no sideways knockback. Landing it from the air makes it a downslam, which goes through block and leaves the target grounded. |
| Block | Held. Covers the front 180 degrees, slows you sharply, and you cannot do anything else. Beaten by downslams, grabs, some named moves, and hits from behind. |
| Perfect block | Blocking an M1 with good timing gives a faint sound and makes your next basic attack a critical hit worth three normal hits. JJS has a similar block-then-strike counter. |
| Three dashes | Front dash is an attack (about 4 damage, blockable, punishable on a miss) on a 5 to 6 second cooldown shared with the back dash. Side dash is pure movement on a 2 second cooldown. Back dash briefly avoids M1s. |
| Ragdoll | About 2 seconds of helplessness, then 0.5 seconds of stun immunity on getting up. |
| Evasive (ragdoll cancel) | A side or back dash while ragdolled gets you up at once. TSB limits it with a cooldown. JJS uses a gauge that fills mostly from damage taken, so the player who is losing earns it faster. Baiting the other player's evasive is the central mind game. |
| Wall combo | Landing a finisher next to a wall and then front dashing triggers a character-specific slam for about 12%. |
| Four moves | On keys 1 to 4, each with a cooldown of roughly 15 to 22 seconds. Many have a variant that triggers from the air, from holding a key, or from pressing the move a second time. |
| Awakening | A meter fills from damage dealt (350 damage for most TSB characters). Activating it gives a burst and brief invincibility, then swaps the four moves for four stronger ones for a limited time. |
| Armor and i-frames | Individual moves grant armor (cannot be interrupted by M1s), hyperarmor or invincibility at set moments. |

Sources: [TSB wiki, Basic Combat](https://the-strongest-battlegrounds-rblx.fandom.com/wiki/Basic_Combat), [rblxguide on TSB evasive and dashes](https://rblxguide.com/games/the-strongest-battlegrounds/updates/ragdoll-cancel-and-evasive), [NamuWiki on JJS](https://en.namu.wiki/w/Jujutsu%20Shenanigans), [NamuWiki on TSB](https://en.namu.wiki/w/The%20Strongest%20Battlegrounds).

## Move types

The TSB wiki sorts every move into a small set of types. A good kit mixes them rather than stacking one kind:

- **Basic**: full damage after a windup.
- **Barrage**: many hits that build to full damage.
- **Grab**: pulls the target in; some go through block.
- **Area**: hits several players.
- **Mobility**: carries the user forward.
- **Counter**: a stance that negates a hit and strikes back, and leaves the user open if nothing hits it.
- **Projectile**: ranged, and can be reflected.
- **Extender**: continues a combo, often on a target who is already down.
- **Variant**: an alternate version of a move.

TSB's sword character is a useful shape for a sword kit: a dash slash, an air launcher that carries the target up and back down, a leap that has a diving variant, and a counter that also hits bystanders.

Sources: [TSB wiki, Basic Combat](https://the-strongest-battlegrounds-rblx.fandom.com/wiki/Basic_Combat), [rblxguide on Blade Master](https://rblxguide.com/games/the-strongest-battlegrounds/characters/blade-master).

## Counters

- Rare on purpose. TSB has about five across its whole roster.
- A counter negates the incoming hit and punishes the attacker, but using one when nothing hits you leaves you open.
- They sit on long cooldowns (around 17 seconds for the base-form ones).
- Wikis list what each counter cannot stop, typically grabs, area attacks and some ultimates.
- "Counter spam" still shows up in player complaints, so cooldown and miss penalty matter.

Sources: [TSB wiki, Hero Hunter](https://the-strongest-battlegrounds-rblx.fandom.com/wiki/Hero_Hunter), [NamuWiki on TSB](https://en.namu.wiki/w/The%20Strongest%20Battlegrounds).

## Why the genre works

- **No progression gating in fights.** Players fight at full power from the first minute, and purchases are cosmetic, so skill decides outcomes. This is the main thing separating battlegrounds games from anime RPGs.
- **Ultimates are the marketing.** Short, spectacular cinematic moves get clipped and shared.
- **Status is visible.** TSB gives the server's top kill streak a glowing aura and chat announcements from 10 kills, runs a monthly kill leaderboard with titles, and hands out emotes as kills add up.
- **Short sessions, frequent new characters.** Each new moveset is an update that brings players back.
- **Fits phones.** Four to six abilities map well to touch buttons.
- **Game feel.** Developers who ask why their combat feels flat get the same advice: hit pause, camera shake or a field-of-view kick, punchy sounds with slight pitch variation, bigger particles, and animations that show the character recovering from the swing.

What JJS added on top of the TSB template: nearly everything on the map is destructible (finishers and skills break terrain, and it regrows), wall runs, a per-character special key, and a private-server build mode.

Sources: [RoWatcher on the genre](https://rowatcher.com/news/why-anime-battlegrounds-are-taking-over-roblox-in-2026), [NamuWiki on TSB](https://en.namu.wiki/w/The%20Strongest%20Battlegrounds), [NamuWiki on JJS](https://en.namu.wiki/w/Jujutsu%20Shenanigans), [DevForum on impact](https://devforum.roblox.com/t/how-would-i-go-about-making-my-combat-feel-more-impactful/2042214), [DevForum on combat feel](https://devforum.roblox.com/t/help-with-combat/3844625).

## How they make money

Both sell access and cosmetics, never power:

- Early access to unreleased characters (about 300 to 350 Robux)
- Custom kill sound
- Extra emote slots and emote pages
- An outfit that appears when you awaken
- VIP perks and upgraded private servers
- JJS also pays a small in-game currency per kill, spent on emotes, skins and victory effects

Sources: [NamuWiki on TSB](https://en.namu.wiki/w/The%20Strongest%20Battlegrounds), [NamuWiki on JJS](https://en.namu.wiki/w/Jujutsu%20Shenanigans).

## Known problems to design around

- **Teaming** is the longest-running complaint in both games. Both built a "burst" that frees a player who is hit by a second attacker while stunned, and both have reworked it repeatedly.
- **Counter spam and hit-and-run** play.
- **No tutorial.** JJS has no training area, and new players get farmed near spawn.
- **Destruction side effects.** Debris can trap players and block moves.
- **Exploit scripts** for auto combos, which is why the server must own hit validation.
- **Genre fatigue.** There are dozens of battlegrounds games and attention concentrates on a handful.
- **Borrowed IP.** Most are unlicensed fan projects that exist because publishers tolerate them.

Sources: [NamuWiki on TSB](https://en.namu.wiki/w/The%20Strongest%20Battlegrounds), [NamuWiki on JJS](https://en.namu.wiki/w/Jujutsu%20Shenanigans), [Sportskeeda JJS beginner guide](https://www.sportskeeda.com/roblox-news/jujutsu-shenanigans-guide), [RoWatcher on the genre](https://rowatcher.com/news/why-anime-battlegrounds-are-taking-over-roblox-in-2026).

## How combat is built on Roblox

- The client plays its own attack and detects hits for instant feedback, then reports the hit. The server re-checks range, cooldown, stun and invincibility before applying anything, and never trusts a damage number.
- One server-side state per character (idle, attacking, blocking, stunned, dashing) with an end time, replicated as attributes, instead of many separate flags.
- Effects and animations play on each client, never from the server, so they stay smooth under lag.

Sources: [DevForum, hitbox on server or client](https://devforum.roblox.com/t/combat-hitbox-server-or-client/4535993), [DevForum, combat in a battleground game](https://devforum.roblox.com/t/how-to-handle-combat-in-a-battleground-game/4179119), [DevForum, replicating VFX and animations](https://devforum.roblox.com/t/best-way-to-replicate-vfxanimations-for-a-battlegrounds-game-tsbjjs-style-architecture/4814813).

## Murim games already on Roblox

- **Murim Cultivation**: meditate, gather qi, break through realms. About 9 million visits. Its combat has light and heavy attacks, feints, tap-to-parry and hold-to-block, and a ragdoll cancel.
- **Martial Arts World**: describes itself as a parry-based murim fighting RPG where you fight with fists or steel.
- **Demonic Cultivation**: realms, combat styles, an awakened mode and player-run sects.

All three are RPGs where power comes from progression. None is a battlegrounds game with equal-power fights, which is the gap this project aims at.

Sources: [Murim Cultivation on Roblox](https://www.roblox.com/games/13645439359/Murim-Cultivation), [Martial Arts World on Roblox](https://www.roblox.com/games/81839945715364/Martial-Arts-World), [Demonic Cultivation on Roblox](https://www.roblox.com/games/128570156169964/Demonic-Cultivation), [bladerpg murim games list](https://www.bladerpg.com/en/murim-games/).

## What this changes in our design

| Finding | Decision |
|---|---|
| Uppercut and downslam finishers | Adopt in the combat core. Cheap to build, and they create the block mix-up. |
| Front, side and back dashes | Adopt, replacing the single dash. |
| Perfect block | Adopt as a parry. It suits a murim game and rewards timing. |
| Evasive | Adopt with a cooldown first. Try the JJS-style gauge if comebacks feel too rare. |
| Guard meter | Drop. The genre uses downslams and guard-break moves instead, which is easier to read. |
| Fixed four-move kits | Adopt. A "martial art" is our version of a character: one per style at launch, more later. This replaces free-form technique slots. |
| Counters | Adopt, one per art, with a long cooldown and a real miss penalty. |
| Awakening and ultimates | Adopt, moved out of "deferred". Two ultimate moves per art at first instead of four. |
| Equal power in PvP | Already planned as arena normalization. The research is the strongest argument for keeping it. |
| Visible status | Adopt as a defending-champion aura and win streak announcements. |
| Anti-teaming burst | Adopt for the tournament. |
| Tutorial | Adopt. The first gate elder teaches block, dash and evasive. |
| Cosmetic-only monetization | Adopt as a rule. |
| Wall combos | Later. The tournament ring has open edges, so knockback toward the edge plays this role. |
| Full destruction | Later. It is JJS's signature, but it is expensive and has known side effects. |
| Duels and ranked | Later, as a sparring ring between tournaments. |
