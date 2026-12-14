# Murim Mountain: design

Working title. Written 2026-12-14 from the first design conversation. Every number here is a starting value to tune in playtests, and each one belongs in `src/shared/Config/`.

## Pitch

A Roblox game for manhwa readers. You join a mountain sect as a new disciple, train your body and qi, break through martial realms, and climb the mountain tier by tier. Every 10 minutes a bell rings and anyone who wants to can fight in a free-for-all tournament at the peak.

## Setting rules

- Generic murim: a mountain sect, plum blossoms, elders, disciples, realm names.
- No names, characters, techniques, story or art from any existing manhwa, novel or game.
- Ninja Legends (training loop) and The Strongest Battlegrounds (combat feel) are structural references only. Never copy their assets, names or UI.

## Core loop: train, climb, break through

1. **Train** at stations to raise three stats.
   - **Strength**: strike posts or dummies. Scales damage outside the arena.
   - **Qi**: meditate under the waterfall or on a rock. Powers techniques and breakthroughs.
   - **Footwork**: run the stairs carrying water buckets. Raises speed and jump, and gates the climb.
2. **Climb** to the next tier. The path up is a short parkour section that needs enough Footwork.
3. **Beat the gatekeeper.** An elder stands at each gate. Version 1 is a damage check against an HP bar. Once combat exists, it becomes a real duel.
4. **Break through.** At a qi threshold you reset your three stats for the next realm and a permanent multiplier. It plays an aura burst and a server-wide announcement.

Realms, in order: Third-rate, Second-rate, First-rate, Peak, Transcendent.

Every player shows their realm title and aura overhead. Showing off is a large part of the appeal.

### Mountain

Five tiers, each with a checkpoint, the three station types (stronger versions higher up), a weapon rack and a gate with its elder. The arena sits at the peak but is reached by tournament teleport, so new players can fight too.

## Fighting styles: fist or sword

Players choose a style and can switch for free at any weapon rack, but not during a fight or a tournament round. The choice changes the M1 chain, the look and which techniques can be equipped. It never changes stats, so switching costs no progress: Strength training feeds both styles.

| | Fist | Sword |
|---|---|---|
| Role | Fast, close, combo pressure | Reach, heavier hits, ring-outs |
| Chain | 4 hits | 4 hits |
| Range | 5 studs | 8 studs |
| Hitbox | Narrow, in front | Wide arc |
| Damage (arena, 100 HP) | 3, 3, 3, 5 | 4, 4, 4, 7 |
| Time between hits | 0.30 s | 0.42 s |
| Move speed while attacking | 80% | 50% |
| Finisher | Palm strike, short knockback, quick recovery | Sweeping slash, long knockback |
| Recovery after a whiff | 0.35 s | 0.60 s |

Both chains work out to roughly the same damage per second. Fist stays on its target and is safer when it misses. Sword hits from further away and knocks people toward the edge, but a missed swing can be punished.

The M1 system reads everything from a per-style config table (damage, range, hitbox, timings, stun, knockback, animation and sound ids), so a third style later is only new data and animations.

## Combat (TSB-style feel)

The minimum kit:

- **M1 chain**: 4 hits, the last one knocks back and ragdolls.
- **Block**: reduces damage from the front. Breaks under a finisher or sustained hits, and a break stuns.
- **Dash**: on a cooldown, with a short invincibility window.
- **Hitstun**: being hit briefly locks your actions. This is what makes combos possible.
- **Techniques**: 2 or 3 equipped skills on cooldowns, unlocked from manuals.
- **Feedback**: hit sparks, sound, slight camera shake and a brief freeze on impact.

Technical rules:

- One server-side state machine per player: idle, attacking, stunned, blocking, dashing, ragdolled. Every action checks it.
- Hits are server-validated. The client plays its own animation and effects at once, and the server checks range, timing and state before applying damage. The server never accepts a damage number from a client.
- PvP only happens inside the arena. Everywhere else is a safe zone.

Not in the first version: ultimates and destructible terrain.

**Playtest gate:** M1s, block and dash must be fun in an empty arena with two players before techniques or the tournament are built on top.

## Tournament

- Runs every 10 minutes per server. A bell rings across the mountain and a countdown shows on the HUD.
- Opt-in. Players get a prompt and are never pulled in while idle.
- Fighters teleport to a raised ring at the peak. Falling off eliminates you.
- The ring shrinks over time so rounds last 2 to 3 minutes.
- Stats are normalized in the arena: everyone has the same HP and base damage. Progress gives more technique choices, plus your aura and title, never more raw power.
- Needs at least 4 fighters. With fewer, NPC disciples fill the gaps or the round is skipped.
- Last one standing wins a temporary champion title and aura. Everyone earns qi for each knockout.
- Eliminated players spectate until the round ends, then return to where they were.

## Collection and quests

- **Technique manuals**: rolled or found, with rarities from common to mythic. Each is a fist, sword or universal technique. Outside the arena a technique is mostly a damage multiplier plus effects.
- **Elixirs and herbs**: rare pickups around the mountain that give temporary boosts.
- **Sect chores**: short quests such as "carry 20 buckets" or "defeat the second gate elder".

## Later

- Bandit mobs on each tier, using the combat system.
- Ultimates and destructible terrain.

## Build order

1. Setup: scaffold and saving.
2. Training loop: stats, stations, mountain, climb, gatekeepers (damage check), breakthrough, auras, HUD.
3. Combat core: style choice, state machine, hits, fist and sword M1s, block, dash, hitstun, feedback, then the playtest gate, then techniques.
4. Tournament.
5. Collection and quests.
6. Later items.
