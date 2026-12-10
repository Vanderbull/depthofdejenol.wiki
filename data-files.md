Data Files

If deleted, these files are recreated on a subsequent execution of Mordor.exe, and are not necessary for the program to run. Deleting any of these erases what they contains, returning the data to how it would've been upon the original startup of Mordor.

    mdata4.mdr: Character information V
    mdata6.mdr: General Store contents V
    mdata7.mdr: Current guildmasters V
    mdata8.mdr: Automap data V
    mdata9.mdr: Guild logs V
    mdata10.mdr: Current condition of dungeon (ie, treasure chest locations, presence of monsters in certain rooms)
    mdata12.mdr: Existing parties V
    mdata13.mdr: Library entries V
    mdata14.mdr: Hall of records V
    mdata15.mdr: Confinement creatures V

Vital .mdr Files

These files should not be deleted under any circumstance.

    mdata1.mdr: Race and guild information V / gamedata ?
    mdata2.mdr: Spells V
    mdata3.mdr: Items V
    mdata5.mdr: Monsters V
    mdata11.mdr: Dungeon layout V
    mg11.dll: Image files


https://github.com/JKaniarz/libDejenol/blob/master/libDejenol/MLoader.cpp

### MDATA5 (Monsters V) — columns and the `deleted` field

MDATA5 holds one row per monster. The converter exports 56 columns, but the runtime
CSV has 57 (an extra trailing `unknown`). Notable fields:

- `id`, `name`, `levelFound`, `hits`, `att`, `def`, ... — standard monster stats.
- `deleted` (column 55) — **not a boolean delete flag.** It is a numeric word
  (int16) ranging 0–91 (83 distinct values across the 401 monsters; ~97% non-zero).
  A boolean would be only 0/1. Despite the name, `EncounterBuilder` does **not**
  filter on it — monsters are selected by `levelFound`, so every monster spawns
  regardless of this value. There is no boolean "deleted" flag to clear; rows with
  value `1` (Kobold, Outcast Goblin, Goblin, Numanog, Weaponist, Gargantuan,
  Footpad, Thug, Pickpocket) are ordinary live monsters, not excluded.
- `unknown` (column 56) — trailing column present in the exported CSV but not
  emitted by the converter; its meaning is undocumented.

Implication: do not treat the `deleted` column as a spawn/exclusion flag. If a
real delete/exclude mechanic is needed, add an explicit boolean field and filter
on it in EncounterBuilder rather than reusing this numeric column.

### Column names / header

- The **runtime `MDATA5.csv` already has a 57-name header row** (incl. `deleted`
  and `unknown`), and the game **consumes it by name** — `gameStateManager.cpp`
  reads the header line and maps each field via `entry[headers[i]] = fields[i]`
  (see `loadMonsterData`). So the CSV carries and uses its column names.
- The **`.MDR` is binary fixed-offset** and cannot hold text column names; its
  name↔offset map is the converter's `MONSTER_HEADERS` (56 fields) plus the
  schema below.
- The authoritative **index↔name schema for all 57 CSV columns** is
  `tools/monsterconverter/data/MDATA5.columns.csv` (generated from the real
  header). Note the MDR has 56 fields; the CSV's 57th (`unknown`) is a converter
  non-output.