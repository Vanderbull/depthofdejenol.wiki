# Viking Bloodlines - a parallel, proposed roster

This is a **parallel** page to [Bloodlines](Bloodlines.md). It proposes **nine
viking-inspired races** that mirror the current nine **exactly** - same stats,
vitality, build, signature traits, guild affinity, resistances and alignment -
but under new Norse-inspired names (ASCII-only, no Swedish/special characters).
They are intended to **replace the current races in a future version**; they are
a design proposal, not active content.

The current nine (Human, Elf, Giant, Gnome, Dwarf, Ogre, Morloch, Osiri, Troll)
remain the live, playable roster until a future version deliberately swaps them.

## The schema - every race is a Bloodline with 8 facets

Same schema as `Bloodlines.md`:

1. **Lineage** - origin and identity (narrative).
2. **Vitality** - lifespan tier + `maxAge` + `expFactor` (Short/Normal/Long).
3. **Build** - size (Small/Normal/Big/Very Big) + toughness.
4. **Nature** - one signature mechanical trait (the race's identity).
5. **Predisposition** - stat `min` / `max` per attribute (`start = min`).
6. **Affinity** - guild eligibility as a matrix (blocked guilds listed).
7. **Resistances** - elemental/status resistances.
8. **Alignment** - allowed Good/Neutral/Evil (all / Good only / G-E no Neutral).

## The nine Viking Bloodlines

> `min`/`max` are per STR/INT/WIS/CON/CHA/DEX. `start = min`. Affinity lists the
> guilds that are **blocked**; "all" = no guild blocked. These values are
> **identical** to the current nine in `Bloodlines.md` / `docs/RACES.md` - only
> the name and lineage are viking-themed. All names are ASCII-only.

| Race | Lineage | Vitality (maxAge / exp) | Build (size) | Nature (signature) | Predisposition min / max | Affinity (blocked guilds) | Resistances | Alignment |
|---|---|---|---|---|---|---|---|---|
| **Nordmenn** | the seafaring folk | Normal 100 / 3 | Normal | **Quick Learners** - fastest skill/level gains | 4/4/4/6/5/6 / 17/18/18/17/18/18 | all (none) | none | all (G/N/E) |
| **Alfar** | the old forest folk | Long 400 / 7 | Small | **Spell Affinity** - excellent casters; resists Magic/Mind | 3/7/7/3/3/3 / 15/20/20/16/18/18 | Villain | Mind, Magic | all (G/N/E) |
| **Jotnar** | the highland titans | Long 225 / 7 | Very Big | **Titan's Frame** - very high STR/CON; hard to hit *and* kill | 12/4/3/9/2/3 / 25/17/17/19/16/18 | Mage, Wizard, Thief | Fire, Cold, Electric, Poison, Disease, Spell | Good only |
| **Dvergar** | the underground tinkers | Long 300 / 7 | Normal | **Tinker's Mind** - high INT/CHA; artisan/lucky | 4/7/5/3/9/6 / 17/19/19/17/22/18 | all (none) | Mind | all (G/N/E) |
| **Svartar** | the deep-delvers | Medium 275 / 5 | Small | **Stonehide** - poison resistance; hard to hit | 3/3/7/3/3/5 / 18/18/19/19/17/18 | Mage, Sorcerer, Wizard | Fire, Cold, Poison, Disease, Spell | Good only |
| **Thursar** | the brute clans | Medium 265 / 6 | Big | **Brute Force** - very high STR/CON; hard to kill | 9/3/3/9/3/5 / 20/16/16/21/18/17 | all (none) | Fire, Cold, Poison, Weapon, Spell, Special | all (G/N/E) |
| **Myrkfar** | the shadow folk | Short 175 / 4 | Normal | **Shadow** - low natural resistances (a penalty) | 6/3/5/3/2/5 / 20/17/19/15/14/20 | all (none) | Fire, Cold, Electric, Mind, Magic, Spell, Special | G/E (no Neutral) |
| **Draugar** | the spectral/undead folk | Long 325 / 8 | Normal | **Vitality Resistance** - high natural resistances (~90%) | 5/3/3/7/3/10 / 17/18/17/19/18/22 | all (none) | Electric, Mind, Physical, Spell | Good only |
| **Styrmir** | the brute trolls | Medium 285 / 9 | Normal | **Regrow** - regeneration; brute/artisan | 6/3/3/6/3/6 / 20/18/18/19/17/20 | all (none) | Poison, Disease, Spell | all (G/N/E) |

## Name mapping (current -> proposed viking)

| Current | Proposed viking | Norse root / note |
|---|---|---|
| Human | Nordmenn | "Norsemen" - the seafaring common folk |
| Elf | Alfar | the elves |
| Giant | Jotnar | the jotuns |
| Gnome | Dvergar | the dvergar (dwarves) - clever tinkers |
| Dwarf | Svartar | the dark dwarves - sturdy delvers |
| Ogre | Thursar | the thurs - brute giants |
| Morloch | Myrkfar | the dark folk - shadow folk |
| Osiri | Draugar | the draugar (undead/revenants) |
| Troll | Styrmir | a named troll/giant of Norse myth |

Note: Elf->Alfar and Morloch->Myrkfar (light vs dark folk); Gnome->Dvergar and
Dwarf->Svartar (clever vs sturdy dwarves) - the pairings follow the stat
profiles, not a 1:1 rename of each race.

All names above are plain ASCII (no Swedish diacritics or special characters).

## What this page is / is not

- **Is:** a parallel design proposal - same mechanical facets as the current nine,
  new Norse names, for a future replacement.
- **Is not:** active content. No code, `data/races.json`, `gamedata.json`,
  `MDATA1_races.csv`, `RaceData.cpp` or save data has been changed by this page.
  The current nine remain live.

## To confirm before any future swap

- Confirm the name set (nordmenn/alfar/jotnar/dvergar/svartar/thursar/myrkfar/
  draugar/styrmir) reads cleanly in-game and in saves.
- Decide the swap mechanism (new race ids vs. in-place rename) so existing saves
  and guild affinity keep mapping correctly.
- Whether the current nine stay alongside these (parallel roster) or fully
  replace them.

*Status: design proposal (documented). Not active; current nine unchanged.*