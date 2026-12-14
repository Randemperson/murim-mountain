# Murim Mountain

Working title. A Roblox game for manhwa readers: train at a mountain sect, break through martial realms, climb tier by tier, and fight in a free-for-all tournament every 10 minutes with battlegrounds-style combat. Players pick a fighting style, fist or sword, and a martial art within it.

- Full design: `docs/DESIGN.md`
- Why the combat is shaped this way: `docs/RESEARCH.md`

The owner is fairly new to Luau: explain Roblox-specific concepts briefly the first time they come up.

This file is a starter written before any code existed. Update it as the project takes shape.

## Workflow rules

- Work in **milestones**. They are GitHub issues on this repo, labelled `milestone-0` to `milestone-6`; the `tracking` issue lists them in build order. Close issues from commits (`Closes #n`).
- **Always follow the issue.** Read it in full before starting (`gh issue view <n>`, comments included) and build what it says. If an issue conflicts with another issue, the code, the docs or something the owner said, ask the owner which one wins.
- After each milestone: playtest, read the output log, fix errors, commit, then stop and tell the owner exactly what to playtest. Wait for their go-ahead before the next milestone.
- **Server-authoritative.** The client never decides stats, damage, rolls, rewards or eliminations. Validate every remote (types, rate limits, distance and state checks).
- **All tunables in `src/shared/Config/`.** No magic numbers in logic.
- Small modules, clear names, `--!strict` and Luau type annotations.
- Format with StyLua (`stylua.toml`, pinned in `rokit.toml`): run `stylua src` before committing.
- No Toolbox or free models with scripts. Primitive parts and placeholder meshes first; art is replaced later with Tripo models.

## Design rules that must not drift

- **Generic murim only.** No names, characters, techniques, story or art from any existing manhwa, novel or game. The Strongest Battlegrounds, Jujutsu Shenanigans and Ninja Legends are structural references only: never copy their names, animations, effects or UI. Art and technique names in the docs are placeholders.
- **The arena is normalized.** Same HP and base damage for everyone. Progress gives more arts to choose from and cosmetics, never raw power in PvP. Nothing sold for Robux may affect a fight.
- **Style never changes stats.** Fist and sword differ in M1 chain, look and which arts can be equipped. Strength, Qi and Footwork are shared, so switching style costs no progress.
- **Combat is data-driven.** Each style's M1s and each art's techniques are tables in `Config` (damage, range, hitbox, timings, stun, knockback, move type, armor and invincibility flags, animation and sound ids). Adding a style or an art must not need new combat logic.
- **A martial art is a fixed kit**: 4 techniques plus an awakening with 2 ultimate techniques. No free-form technique slots.
- **One state machine.** Every combat action goes through the server-side fighter state. Hits are reported by the client and validated by the server. Effects and animations play on clients.
- **PvP only in the arena.** The rest of the mountain is a safe zone, and the tournament is opt-in.
- **Build order matters.** Do not build martial arts until playtest gate 1 is closed by the owner, and do not build the tournament until playtest gate 2 is closed.

## Toolchain

Same as the owner's other Roblox project: Rokit, Rojo 7.4.4, StyLua, with `src/shared`, `src/server` and `src/client` mapped by `default.project.json`. Git is the source of truth; never edit synced scripts directly in Studio. The scaffold issue sets this up.
