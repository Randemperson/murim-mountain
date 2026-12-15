# Murim Mountain: design

Working title. First written 2026-12-14, then revised the same day after researching The Strongest Battlegrounds, Jujutsu Shenanigans and similar games (see `RESEARCH.md`). Every number here is a starting value to tune in playtests, and each one belongs in `src/shared/Config/`.

## Pitch

A Roblox game for manhwa readers. You join the Mount Hua Sect as a new disciple, train your body and qi, break through martial realms, and climb the mountain tier by tier. Every 10 minutes a bell rings and anyone who wants to can fight in a free-for-all tournament at the peak, with battlegrounds-style combat where everyone has equal power.

The position: existing murim games on Roblox are RPGs where progression decides fights. This one keeps the cultivation grind for status and variety, and makes the fights themselves about skill.

## Setting rules

- The setting is the Mount Hua Sect. Mount Hua is a real mountain, and the sect has appeared in wuxia and murim fiction by many authors for decades, so the name is shared ground.
- Names that are shared across the genre may be used for arts and internal energy. A name counts as shared when it appears in several unrelated works or is a real-world martial arts term. The current list is under "Technique names" below.
- Nothing that belongs to one series: no characters, plot, art, logos, titles or individual stance names from any single manhwa, novel or game. The four techniques inside each art keep original names for this reason.
- The game's title and thumbnails must not look like an official product of any series.
- Ninja Legends (training loop), The Strongest Battlegrounds and Jujutsu Shenanigans (combat feel) are structural references only. Never copy their assets, names, animations or UI.

## Core loop: train, climb, break through

1. **Train** at stations to raise three stats.
   - **Strength**: strike posts or dummies. Scales damage outside the arena.
   - **Qi**: meditate under the waterfall or on a rock. The breakthrough currency.
   - **Footwork**: run the stairs carrying water buckets. Raises speed and jump, and gates the climb.
2. **Climb** to the next tier. The path up is a short parkour section that needs enough Footwork.
3. **Beat the gatekeeper.** An elder stands at each gate. Version 1 is a damage check against an HP bar. Once combat exists, it becomes a real duel, and the first elder doubles as the combat tutorial.
4. **Break through.** At a qi threshold you reset your three stats for the next realm and a permanent multiplier. It plays an aura burst and a server-wide announcement.

Realms, in order: Third-rate, Second-rate, First-rate, Peak, Transcendent.

Every player shows their realm title and aura overhead. Showing off is a large part of the appeal.

### Mountain

Five tiers, each with a checkpoint, the three station types (stronger versions higher up), a weapon rack and a gate with its elder. The arena sits at the peak but is reached by tournament teleport, so new players can fight too.

## Fighting styles: fist or sword

Players choose a style and can switch for free at any weapon rack, but not during a fight or a tournament round. The choice sets the M1 chain, the look and which martial arts can be equipped. It never changes stats, so switching costs no progress: Strength training feeds both styles.

| | Fist | Sword |
|---|---|---|
| Role | Fast, close, combo pressure | Reach, heavier hits, ring-outs |
| Chain | 4 hits | 4 hits |
| Range | 5 studs | 8 studs |
| Hitbox | Narrow, in front | Wide arc |
| Damage (arena, 100 HP) | 3, 3, 3, 5 | 4, 4, 4, 7 |
| Time between hits | 0.30 s | 0.42 s |
| Move speed while attacking | 80% | 50% |
| Finisher | Palm strike, short knockback | Sweeping slash, long knockback |
| Recovery after a missed hit | 0.35 s | 0.60 s |
| Stun when the finisher misses or is blocked | 0.7 s | 1.0 s |

Both chains work out to roughly the same damage per second. Fist stays on its target and is safer when it misses. Sword hits from further away and knocks people toward the edge, but a missed swing can be punished.

The M1 system reads everything from a per-style config table (damage, range, hitbox, timings, stun, knockback, animation and sound ids), so a third style later is only new data and animations.

## Combat: the universal kit

Every player has these, whatever their style or art. This is the genre-standard kit, and it has to feel good before anything else is added.

- **M1 chain**: 4 hits. The last one knocks back and ragdolls.
- **Finisher variants**: jump before the 4th hit for an **uppercut** that launches straight up for a follow-up. Land the 4th hit from the air for a **downslam** that goes through block and leaves the target grounded.
- **Block**: held. Covers the front half, slows you, and stops M1s and most techniques. It loses to downslams, guard-break techniques and hits from behind. There is no guard meter.
- **Parry**: start blocking just before a hit lands (0.2 s window). You hear a clash, and your next M1 within 2 s is a critical hit for triple damage.
- **Three dashes**:
  - Front dash: a lunge that deals 4 damage and briefly stuns. Blockable, and punishable on a miss. 5 s cooldown, shared with the back dash.
  - Side dash: movement only. 2 s cooldown.
  - Back dash: briefly avoids M1s.
- **Hitstun**: being hit locks your actions for a moment. This is what makes combos possible.
- **Ragdoll**: 2 s on the ground after a finisher, then 0.5 s of stun immunity when you get up.
- **Evasive**: side or back dash while ragdolled to get up at once. 25 s cooldown, shown on the HUD. Baiting the other player's evasive is the main mind game.
- **Feedback**: hit sparks, punchy sounds with slight pitch variation, camera shake, a brief freeze on impact, and animations that show recovery after a swing.

Technical rules:

- One server-side state per fighter (idle, attacking, stunned, blocking, dashing, ragdolled) with an end time. Every action checks it.
- Hits are server-validated. The client plays its own animation and effects at once and reports the hit; the server checks range, timing, cooldown and both fighters' states before applying damage. The server never accepts a damage number from a client.
- Effects and animations play on each client, not from the server.
- PvP only happens inside the arena. Everywhere else is a safe zone.
- Touch controls are part of the kit, not an afterthought: M1, block, dash, four techniques and awaken all need buttons.

**Playtest gate 1:** the universal kit must be fun in an empty arena with two players (fist against fist, sword against sword, fist against sword) before martial arts are built.

## Martial arts: the movesets

A martial art is this game's version of a battlegrounds character. It is a fixed kit, not a set of free slots:

- 4 techniques on keys 1 to 4, each with a cooldown
- 1 awakening with 2 ultimate techniques

Each art belongs to one style. The launch has one art per style, Bamboo Leaf Hand and Six Harmonies Sword, and both are free. More arts come later through manuals, up to the Twenty-Four Movement Plum Blossom Sword at the top.

Techniques are built from a small set of move types: basic, barrage, grab, area, mobility, counter and extender. Each kit follows the same template so the two arts are comparable:

| Slot | Job | Fist: Bamboo Leaf Hand | Sword: Six Harmonies Sword |
|---|---|---|---|
| 1 | Gap closer and combo starter | Leaf Step: a lunging strike | Stream Step: a dash-through slash |
| 2 | Launcher and extender | Rising Palm: launches, and can pick up a downed target | Rising Crescent: launches. Used in the air it becomes a diving cut that grounds the target |
| 3 | Heavy pressure | Hundred Leaves: a barrage whose last hit breaks guard | Scattering Rain: a wide multi-slash with long knockback |
| 4 | Counter | Bending Bamboo: give way to the attack, then snap back with a throw | Still Water: deflect and riposte, staggering anyone close |

Technique cooldowns start around 15 to 20 s. Some techniques grant armor (M1s do not interrupt them) or brief invincibility at set moments; these are flags in the technique's config.

### Counters

- A short stance (0.7 s). If an M1 or a counterable technique hits you from the front during it, the hit is negated and you strike back.
- If nothing hits you, you are stuck for 1 s and open to punishment.
- 17 s cooldown.
- Counters do not stop grabs, area attacks or ultimate techniques.

### Awakening

- A meter fills from damage you deal. It needs 150 damage in the arena, so a strong player awakens about once a round. It resets each round.
- Activating it plays a short pose with invincibility and a shockwave that pushes nearby fighters back, then lasts 30 s.
- The awakened state is named for your internal energy art. Everyone starts with **Violet Mist Divine Art**, which wraps you in a violet aura. **Polaris Energy** is the top internal art, with a starlight aura. It comes from manuals and changes the look, never the numbers.
- While awakened, your 4 techniques are replaced by your art's 2 ultimate techniques.

| | Bamboo Leaf Hand | Six Harmonies Sword |
|---|---|---|
| Ultimate 1 | Mountain Breaker: a cinematic single-target finisher | Thousand Cuts: a cinematic single-target finisher |
| Ultimate 2 | Tremor Stomp: an area hit around you | Severing Line: a long line slash, strong for ring-outs |

Ultimates are the moments players will clip and share, so they get the best animation and effects in the game.

## Technique names

Arts and internal energy use names that are common across murim fiction. The moves inside each art are original.

| Tier | Sword art | Fist art | Internal energy (awakening look) |
|---|---|---|---|
| Starter, free | Six Harmonies Sword | Bamboo Leaf Hand | Violet Mist Divine Art |
| Rare | Plum Blossom Sword | Iron Palm | |
| Top | Twenty-Four Movement Plum Blossom Sword | Plum Blossom Fist | Polaris Energy |

Where each name stands:

- **Twenty-Four Movement Plum Blossom Sword**: the genre's standard pinnacle art for Mount Hua. It appears under this name in several unrelated Korean murim series.
- **Plum Blossom Sword**: the sect's signature style across the genre.
- **Six Harmonies Sword** and **Bamboo Leaf Hand**: Mount Hua's foundation sword art and hand technique in more than one series. "Six harmonies" is also a real-world martial arts term.
- **Plum Blossom Fist** and **Iron Palm**: names of real-world kung fu traditions.
- **Violet Mist Divine Art**: Mount Hua's internal art across the genre. It originated in Jin Yong's novels and has been reused widely since. Use the name only.
- **Polaris Energy**: the owner's pick. It could not be traced to a shared convention or to a specific series, so confirm where it comes from before launch. Keep it as an energy name: a "North Star" fist art would read as a different, famous manga.

Tiers describe rarity and spectacle. In the arena every art uses fixed damage values, so the top art is the hardest to get and the best looking, never the strongest.

The top sword art's kit, with original move names: First Bloom (gap closer), Rising Branch (launcher), Petal Storm (wide multi-slash), Frost Guard (counter), and the ultimates Mountain in Bloom (cinematic finisher) and Petal Tide (a wave of blossoms across the ring). Plum blossoms should bloom from every swing.

**Playtest gate 2:** both arts, counters and awakening are tested by the owner before the tournament is built.

## Tournament

- Runs every 10 minutes per server. A bell rings across the mountain and a countdown shows on the HUD.
- Opt-in. Players get a prompt and are never pulled in while idle.
- Fighters teleport to a raised ring at the peak. Falling off eliminates you.
- The ring shrinks over time so rounds last 2 to 3 minutes.
- **Stats are normalized in the arena**: everyone has the same HP and base damage. Realm, Strength and elixirs do not apply. Progress gives more arts to choose from, plus your aura and title, never more raw power. This is the rule the whole genre is built on.
- Needs at least 4 fighters. With fewer, NPC disciples fill the gaps or the round is skipped.
- **Anti-teaming**: a fighter who is hit by a second attacker while already stunned by another gets a burst: a free evasive and a moment of immunity.
- Last one standing wins a champion title and aura that lasts until the next round ends. Winning again keeps it and grows a visible streak, announced to the server.
- Everyone earns qi for each knockout.
- Eliminated players spectate until the round ends, then return to where they were.

## Collection and quests

- **Art manuals**: unlock additional martial arts and internal energy arts, following the tiers under "Technique names". Rarity reflects how hard an art is to get and how flashy it looks, never how strong it is. Rolled with qi earned in game.
- **Elixirs and herbs**: rare pickups around the mountain that give temporary training boosts.
- **Sect chores**: short quests such as "carry 20 buckets" or "defeat the second gate elder".

## Money

Cosmetics and access only, never power in a fight. Candidates, following the genre: aura and awakening looks, knockout sounds, emote slots, early access to new arts, private servers. Nothing is decided yet.

## Later

- Bandit mobs on each tier, using the combat system
- A sparring ring for opt-in 1v1 duels between tournaments
- Finishers: special knockout animations for certain techniques
- Emotes, and leaderboards for tournament wins
- Wall combos and destructible terrain

## Build order

1. Setup: scaffold and saving.
2. Training loop: stats, stations, mountain, climb, gatekeepers (damage check), breakthrough, auras, HUD.
3. Combat core: style choice, state machine, hits, fist and sword M1s, finisher variants, block, parry, dashes, hitstun, evasive, feedback, touch controls, then playtest gate 1.
4. Martial arts: the art framework, both launch arts, counters, awakening, the tutorial elder, then playtest gate 2.
5. Tournament.
6. Collection and quests.
7. Later items.
