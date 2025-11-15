# characterconverter in progress

Verified version of MDATA4.MDR to be 1.1 and also the basic functionality of the tool is working
    Header 1 = Version: 1.1
Everything printed to screen but not translated into csv or other format

---

﻿    namespace MordorDataLibrary.Models;

    [DataRecordLength(StaticValues.Data04RecordLength)]
    [UsedImplicitly(ImplicitUseTargetFlags.WithMembers)]
    public class DATA04Characters : IMordorDataFile
    {
        [NewRecord]
        public string Version { get; set; } = null!;

        [NewRecord]
        public short PartialCharacterCount { get; set; }

        public List<Character> CharacterList { get; set; } = [];
    }


    Record size: 2900

    Header 1:   vbstring  File version number
    Header 2:   int16     Number of active (un-deleted) characters

    Offset      Vartype          Fieldname
    --------------------------------------
    0-29        string(30)       Name
    30-31       int16            Race
    32-33       int16            Alignment
    34-35       int16            Sex
    36-39       single           Days Old
    40-41       int16            Current SP
    42-43       int16            Current dungeon level
    44-45       int16            Current x coordinates
    46-47       int16            Current y coordinates
    48-51       single           Atk
    52-55       single           Def
    56-69       int16(7)         Base stats (7th is unused)
    70-83       int16(7)         Modded stats (7th is unused)

    84-821      Inventory(41)    18 bytes per item
                int16            Atk
                int16            Def
                int16            Item index
                int16            Item ID
                int16            Alignment
                int16            Charges
                int16            Equipped
                int16            ID Level
                int16            Cursed

    822-1559    Bank(41)         18 bytes per item
                int16            Atk
                int16            Def
                int16            Item index
                int16            Item ID
                int16            Alignment
                int16            Charges
                int16            Equipped
                int16            ID Level
                int16            Cursed

    1560-1631   int16(36)        Equipped Items by Slot
    1632-1639   int64            Unused
    1640-1641   int16            Unused
    1642-1643   int16            Direction Facing
    1644-1645   int16            Unused
    1646-1653   currency         Total experience
    1654-1661   currency         Gold on hand
    1662-1663   int16            Current HP
    1664-1665   int16            Max HP
    1666-1673   currency         Gold in bank
    1674-1675   int16            Extra swings
    1676-1677   int16            Active Guild
    
    1678-2061   GuildStatus(16)  32 bytes per record
                int16            CurrentLevel
                currency         Current Experience
                int16            Quest
                int16            Quested item/monster ID
                int16            Is quest completed
                single           Atk
                single           Def

    2062-2226   Companion(5)    
                string(15)       Custom name
                int16            Monster ID
                int16            Companion slot
                int16            Current HP
                int16            Max HP
                int16            Alignment
                int16            Atk
                int16            Def
                int16            Bind level
                int16            ID level

    2227-2228   int16            Hands occupied
    2229-2230   int16            Rez spell cast on player
    2231-2232   int16            Raise success chance
    2233-2262   string(30)       Character currently performing rez on player

    2263-2334   single(9)        Character stats
                                 Kills
                                 Deaths
                                 Comp Kills
                                 Monster quests
                                 Item quests
                                 Time played (ticks?)
                                 Character creation date (days after 1/1/1900)
                                 Unused
                                 Unused

    2335-2346   int16(6)         Character Options (from control panel)
    2347-2362   int16(8)         Status effects
    2363-2386   int16(12)        Resistances
    2387-2390   int32            Temp buffs from spells
    2391-2414   int16(12)        Temp resistances from spells
    2415-2416   int16            Type of deadness (stoned, killed, alive, etc)
    2417-2418   int16            CarriedCorpseID
    2419-2428   string(10)       Password

    2429-2806   Saved window states 18 bytes per item
                int32            Left
                int32            Top
                int32            Height
                int32            Width
                int16            Window ID

    2807-2808   int16            Record line number (?)
    2809-2812   int32            XP needed to pin
    2813-2816   int32            Abilities from equipped items (mask)
    2817-2840   int16(12)        Resists from items
    2841-2844   int16(2)         Items equipped in each hand
    2845-2846   int16            Some AtkDef placeholder thingy
    2847-2868   int16(11)        Buffer slots
    2869-2870   int16            Current map area number
    2871-2872   int16            Unused
    2873-2874   int16            Unused
    2875-2876   int16            Sanctuary X
    2877-2878   int16            Sanctuary Y
    2879-2880   int16            Sanctuary Level
    2881-2886   int32(3)         Current location awareness
