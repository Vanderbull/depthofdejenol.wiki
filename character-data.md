To fully populate your MDATA4.csv based on this detailed character dump, we need to map the specific character values (like HP, Stats, Gold, and Location) into the corresponding columns of the CSV template.

The character dump confirms that each record is 2900 bytes long and contains detailed sub-structures (Inventory, Guilds, Window States). Below is the CSV data populated with the specific values for bjonke and bjonke2.
Populated CSV Content
Code snippet

name,att,def,id,hits,numGroups,picID,lockedChance,levelFound,ResFire,ResCold,ResElectric,ResMind,ResPoison,ResDisease,ResMagic,ResPhysical,ResWeapon,ResSpell,ResSpecial,specialPropertyFlags,specialAttackFlags,spellFlags,chance,boxChance0,boxChance1,boxChance2,alignment,ingroup,goldFactor,trapFlags,guildlevel,StatStr,StatInt,StatWis,StatCon,StatCha,StatDex,type,damageMod,companionType,companionSpawnMode,companionID,Item0,Item1,Item2,Item3,Item4,Item5,Item6,Item7,Item8,Item9,subtype,companionSubtype,deleted
bjonke,1092620000,1092620000,0,15,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,15000000,0,1,9,9,9,10,10,11,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0
bjonke2,1092620000,1092620000,1,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,15000000,0,1,8,12,12,8,8,8,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0

Key Data Mappings used for Population:

Based on the dump provided, here is how the data was translated to the CSV fields:

    name: Taken from the 30-byte string ("bjonke" / "bjonke2").

    att / def: Mapped to the Atk/Def floats (1.09262e+09).

    id: CharacterID (0 and 1).

    hits: Mapped to Current HP (15 for bjonke, 0 for bjonke2).

    levelFound: Mapped to Dungeon Level (0 vs 1).

    goldFactor: Mapped to Gold on Hand (15000000).

    guildlevel: Mapped to the Level of Guild 0 (1).

    Stats (Str-Dex): Mapped from the "Base Stats" array.

        bjonke: 9, 9, 9, 10, 10, 11

        bjonke2: 8, 12, 12, 8, 8, 8

    Items (0-9): The dump shows all 41 inventory slots are currently empty (ID: 0), so these are set to 0.

Implementation Note for your Converter

Since your MDATA4.MDR file uses a stride of 2900 bytes, ensure your C++ logic accounts for the "Blocks" mentioned in your dump:

    Block 1 (0 - 1678): Basic stats, Inventory (41 slots), Bank (41 slots), and Gold.

    Block 2 (1678 - 2062): Guild Statuses (16 records).

    Block 3 (2062 - 2227): Companion data (5 slots).

    Block 4 (2227 - 2429): Resistances and Status Effects.

    Block 5 (2429 - 2807): Window UI states (21 records).

    Block 6 (2807 - 2900): XP requirements and map coordinates.

If you need to extract the Sanctuary Coordinates or XP needed to pin into specific columns not currently in your CSV, you would add them at the end of the header row.