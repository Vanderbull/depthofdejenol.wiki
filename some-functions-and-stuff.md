Mordor is a very old game and a consequence is that communities have come and gone. This site is limited to just the forums, for example.
Therefore, to preserve knowledge for future members, modders, and projects, I want to compile a list of calculations the game uses. I'll try to keep them organized.
Right now I'm mostly pulling info from archived pages and Seth's excel sheet. Stuff that I would like to add includes combat damage, perception, multiple swings, etc.

Since I have tried to simplify the information I found to be more intuitive, some information might be incorrect.
This is why I have provided sources so that you can look it up and verify it. All the information is a best guess anyways, since we don't have the game's actual source code and a lot of it was figured out over time.

Here are some links that have been passed around:

[(Archive.org) Some wiki pages](https://web.archive.org/web/20161021091445/http://dejenol.com/index.php?title=Mordor_Spoilers)
[(Discord-hosted download): Seth's SC Tool v1.06.xls](https://cdn.discordapp.com/attachments/688752484143202325/690193749623570487/Seth_SC_Tool_1.06.xls)
[(Discord-hosted download): Slimey's Editor](https://cdn.discordapp.com/attachments/688752484143202325/690170041890766959/slimey_editor.zip)
[(Discord-hosted download): Mordor Editor](https://cdn.discordapp.com/attachments/688752484143202325/690170044055027744/mordor_editor.zip)
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 04:41 AM
Post [#2](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53869)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Aging
Source: [https://web.archive.org/web/20160804023201/...cations_Formula](https://web.archive.org/web/20160804023201/http://dejenol.com/index.php?title=Chance_of_Complications_Formula)

Maximum age, by race
CODE
Human   100
Elf     400
Giant   225
Gnome   300
Dwarf   275
Ogre    265
Morloch 175
Osiri   325
Troll   285
All characters start at the age of 16

Age can be reduced by:
- Potion of Youth (-1 year, -1 CON)
- Dragon's Blood (-10 years, req 20 CON)

Age is increased by:
- Complications (15 years)
- Certain monsters (strong demons and undead, up to 5 years)
- Being raised (7 weeks, 5 days)
- Resting in town (32 days to restore 100% hp, 16 days for 50%, etc)
- Withering traps (4 weeks)
- Reading tomes (4 weeks)
- Waiting for rescue (varies)

Age is responsible for:
- Chance of complications when being raised
- Chance of randomly dying of old age in the dungeon (starts at 98% max age)
- Providing a soft limit on a character; as age increases complications become constant and devastating

Morgue, raising, and complications
Source: [https://web.archive.org/web/20160804023201/...cations_Formula](https://web.archive.org/web/20160804023201/http://dejenol.com/index.php?title=Chance_of_Complications_Formula)

Successful raises:
- Depend on CON
- Have a chance of reducing CON
- Increases Age by 7 weeks and 5 days

Failed raises:
- Can cause complications
- Chance of complications depend on age

Complications:
- Permanently reduces max HP by 16.67% (eg, multiplied by 5/6 or x0.8333)
- Reduces all stats by 5
- Increases Age by 15 years

Notes:
- Being Rocked (teleporting into solid rock) will always result in complications
- Being killed by a Stoning attack will always result in a loss of CON
- Once you reach 98% of your maximum age, you can randomly die in the dungeon (this will have complications due to age)
- Chance of randomly dying increases as age approaches maximum age

Chance of complications
CODE
= (Age * 2 / MaxAge) * 100
Once you have reached half the maximum age, complications will always occur

Chance of losing CON
CODE
= 50 - (CON * 2)
With 25 natural CON, you will no longer risk losing CON after a raise

Chance of successful raise
CODE
CON   %
1    ?? (only available with mods)
2    ?? (only available with mods)
3    63
4    71
5    79
6    87
7    94
8    98
9    98
10   98
11   98
12+  98


Waiting for rescue
On Floor 1, there is a (16/100) chance of being found per day
For other floors, the chance is equal to (17 - Floor) / 10000, for a certain number of days (see chart below)
After this threshold is reached, the chance becomes (17 - Floor) / 1000

CODE
Other Floors = (17 - Floor) / 10000,

100 * ln(dLvl)^2 + 22

[code]
Floor Days  Chance1 Chance2
1      22   0.1600     -
2      70   0.0015   0.015
3     142   0.0014   0.014
4     214   0.0013   0.013
5     281   0.0012   0.012
6     343   0.0011   0.011
7     400   0.0010   0.010
8     454   0.0009   0.009
9     504   0.0008   0.008
10    552   0.0007   0.007
11    596   0.0006   0.006
12    639   0.0005   0.005
13    679   0.0004   0.004
14    718   0.0003   0.003
15    755   0.0002   0.002
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 04:49 AM
Post [#3](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53870)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Quests
Source: [https://web.archive.org/web/20160804023425/...uesting_Formula](https://web.archive.org/web/20160804023425/http://dejenol.com/index.php?title=Questing_Formula)

Quests are assigned based on the current guild level

Monster quests will appear from gLevel 5 onward
Item quests will appear from gLevel 15 onward, with a 25% frequency

There is always a 1% minimum chance of being assigned a quest (mods cannot change this)
There is a 6% chance of not being assigned a quest ("Questmaster lets you off the hook...")

Assigned monsters will be from mLevel=1 to [gLevel / 25], to a maximum of mLevel=10
Assigned items will be from iLevel=1 to ((gLevel / 25, rounded down, max 10) / 1.5) + 1, to a maximum of iLevel=7

"Rare Monsters" have a spawn weight of 9 or less. They are rerolled 74% of the time
"Rare Items" have a spawn weight of 4 or less. They are rerolled 74% of the time
Cursed items, items with iLevel=0, and items worth less than 100g will never be assigned

Due to a bug, there are 4 monsters from mLevel>10 that can be assigned as quests: T'Mana (11), White Dragons (11), Wizards (11), and Grey Molds (13)
Due to a bug, T'Mana cannot spawn (you should forfeit the quest as soon as possible)
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 05:52 AM
Post [#4](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53871)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Trap identification and disarming
Source: [https://web.archive.org/web/20170113224126/...arming_Formulas](https://web.archive.org/web/20170113224126/http://dejenol.com/index.php?title=Trap_Identifying_and_Disarming_Formulas)

Chance to disarm a trap
CODE
= [DEX/2 + WIS/4] + [4.5 + exp(ln(gLvl + 1) / ln(15))] * [thiefMod * 1.4] - [ln(mLvl) * ln(dLvl + 1) * 9.375]
thiefMod = The value stated in the Helplesson for that guild
Minimum chance is 5%, maximum chance is 98%

Chance to identify a trap
CODE
   base = floor(WIS/4) - floor(ln(mLvl) * ln(mDex) * 2.5)
%chance = floor(floor(base + (disarm / 1.2)) + ln(gLvl)^2)
Note that the disarm chance we use in the formula is uncapped (eg not affected by the 5-98% min/max above)
Minimum chance is 2%, maximum chance is 98%

Thieving ability
CODE
= floor[(X-Y) / (Z-Y) * 100]
This appears to be largely cosmetic and only used as a reference on the character tab
Fun fact: In finance, this is called a "stochastic process", equal to =(N-low)/(high-low), it normalizes a value between 0..100

CODE
X = [DEX/2 + WIS/2] + [4.5 + exp(ln(gLvl + 1) / ln(15))] * [thiefMod * 1.4] - [ln(2) * ln(2) * 9.375]
Y = [  2/2 +   2/2] + [4.5 + exp(ln(   1 + 1) / ln(15))] * [       5 * 1.4] - [ln(2) * ln(2) * 9.375]
Z = [ 30/4 +  40/2] + [4.5 + exp(ln( 999 + 1) / ln(15))] * [       9 * 1.4] - [ln(2) * ln(2) * 9.375]
Note: There is a discrepancy for the disarm% above (WIS/4) and the "thieving ability" (WIS/2)
Other character tab calculations might be calculated the same way (eg spellcasting) based on min/max values
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 06:06 AM
Post [#5](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53872)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Experience earned
Source: [https://web.archive.org/web/20160804023412/...Awarded_Formula](https://web.archive.org/web/20160804023412/http://dejenol.com/index.php?title=Experience_Awarded_Formula)

Experience from monsters
CODE
= floor[hits * (9 - ln(hits + 1)) * (20 - ln(hits)) * (mLvl + 50) * companionFactor * guildFactor / 1000] * partyFactor
companionFactor = 1.00 if you do the damage, or 0.25 if a companion does the damage
partyFactor = 1 - (partySize - 1) * 0.04
guildFactor = 1 / (1 + gLvl/333)

Experience from chests
CODE
= floor[disarmChance * mLvl * 0.50 * guildFactor]
See disarming chests above. Note that values here range from 5 to 98
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 07:17 AM
Post [#6](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53873)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Recruiting monsters
Source: [https://web.archive.org/web/20160804023920/...Joining_Formula](https://web.archive.org/web/20160804023920/http://dejenol.com/index.php?title=Chance_of_Monsters_Joining_Formula)

This only applies for monsters asking to join the party.
Charm spells will force a monster to join if the "damage" inflicted is greater than their remaining HP.

Chance for monsters to join
CODE
= rand(1, 3000) <= [CHA * 10 - (mLvl - 1) * 10]
= rand(1, 300)  <= [CHA - mLvl + 1)]
Monsters will never offer to join unless they are the only monster group in a room
Monsters will only join if the character's level exceeds their level
Good monsters will only join Good characters and are not hostile. They are always hostile to Neutral and Evil characters
Neutral monsters can potentially join any character, but are hostile 60% of the time
Evil monsters are always hostile

Join chance% for monsters
CODE
CHA  mLvl                            
     1     2     3     4     5     6     7     8     9     10    11    12    13    14    15
3    1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00
4    1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00
5    1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00
6    2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00
7    2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00  0.00
8    2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00  0.00
9    3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00  0.00
10   3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00  0.00
11   3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00  0.00
12   4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00  0.00
13   4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00  0.00
14   4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33  0.00
15   5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67  0.33
16   5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00  0.67
17   5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33  1.00
18   6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67  1.33
19   6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00  1.67
20   6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33  2.00
21   7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67  2.33
22   7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00  2.67
23   7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33  3.00
24   8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67  3.33
25   8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00  3.67
26   8.67  8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33  4.00
27   9.00  8.67  8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67  4.33
28   9.33  9.00  8.67  8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00  4.67
29   9.67  9.33  9.00  8.67  8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33  5.00
30  10.00  9.67  9.33  9.00  8.67  8.33  8.00  7.67  7.33  7.00  6.67  6.33  6.00  5.67  5.33
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 18 2022, 07:25 AM
Post [#7](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53874)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
Experience and gold requirements
Source: "Seth's SC Tool v1.06" spreadsheet
Source: [https://web.archive.org/web/20170113160036/...r_Level_Formula](https://web.archive.org/web/20170113160036/http://dejenol.com/index.php?title=Experience_Required_for_Level_Formula)

Gold required
CODE
= floor[(LVL-1)^2 * 30.1 + (LVL-1) / 10] * GP
GP = This is the Gold Parameter value found in the data files; Please use "Actual GP" below

Experience required
CODE
= (GUILD_MOD * a + b - 1) * RACE_MOD
  a = (88.09020776 * (LVL-1)^2)
  b = 500/11 * (2 * (LVL-1) - 1)
GUILD_MOD = The "EP" value found in the Helplesson under "Guild Statistics"; Please use "Actual EP" below
RACE_MOD = The "Exp" value found in the Helplesson under "Race Statistics"; Please use "Actual Exp" below[/code]The amount of gold required can be (very) roughly approximated by (level * level * 30), doubling it for thief guilds and halving it for warrior guilds.
The amount of XP required can be approximated by [(TARGET_LVL / LVL)^2 * Current XP], multiplied by the racial modifier

Experience and gold requirements by guild
CODE
Guild     EP   Actual   GP   Actual
Nomad      8    1.000    3    1.300
Warrior   16    2.000    1    1.100
Paladin   19    2.375    2    1.200
Ninja     21    2.625    5    1.500
Villain   21    2.625    5    1.500
Seeker    18    2.250    3    1.300
Thief     15    1.875    9    1.900
Scavenger 18    2.250    7    1.700
Mage      27    3.375    3    1.300
Sorcerer  27    3.375    3    1.300
Wizard    30    3.750    4    1.400
Healer    32    4.000    4    1.400
Actual EP = (EP/8)
Actual GP = (GP/10)+1

Experience requirements by race
CODE
Race  Exp   Actual
Human   3   1.00000000000
Elf     7   1.18544741085
Giant   7   1.18544741085
Gnome   7   1.18544741085
Dwarf   5   1.10551994263
Ogre    6   1.14714602440
Morloch 4   1.05819132268
Osiri   8   1.22165868435
Troll   9   1.25647909518
Actual Exp can be approximated to:
= 1 + [ln(Exp) / ln(3) - 1] / [4.50 - (Exp-4) * (11/90)]
Go to the top of the page
	
 
+Quote Post
[Danjen](https://dejenol.com/forum/index.php?showuser=3498)
	
post Nov 1 2023, 01:28 AM
Post [#8](https://dejenol.com/forum/index.php?showtopic=5156&view=findpost&p=53963)


Fire Master
*********

Group: Mordor MP Prog
Posts: 1,506
Joined: 25-May 07
From: Canada
Member No.: 3,498
referrer:Decklin's Domain



	
MDATA2.mdr
This is for u11 in Slimey's Editor. It is a func pointer that controls how some spells behave.

Sorry, I didn't realize the forum wouldn't accept tabs, so I just replaced them with " :: ", to try and keep it looking nice
CODE
0   ::   Deals damage or heals   ::  
100   ::   Kills target or has no effect   ::  
150   ::   Sets binding to 100   ::   Life Domination
200   ::   Affects entire party   ::  

1   ::   Remove Poison   ::   Cure Poison
2   ::   Remove Disease   ::   Cure Disease
3   ::   Add Levitate   ::   Feather Essence
4   ::   Add Invisible   ::   Sight Veil
5   ::   Add See Invisible   ::   See Invisible
6   ::   Add Protection   ::   Protection
7   ::   Dialog: Teleport   ::   Teleport
8   ::   Dialog: Displacement   ::   Displacement
9   ::   Dialog: Ethereal Portal   ::   Ethereal Portal
10   ::   Removes Paralysis   ::   Remove Paralysis
11   ::   Marks forward tile as rock   ::   Detect Rock
12   ::   Find depth   ::   Detect Depth
13   ::   Find direction   ::   Find Direction
14   ::   Find character   ::   Soul Search
15   ::   Pull character from rock   ::   Retrieve Soul
16   ::   Recalls location   ::   Sanctuary
17   ::   Sets location   ::   Set Sanctuary
18   ::   Remove Poison and Disease   ::   Cure
19   ::   Randomizes caster HP/SP   ::   Fate
20   ::   Return to life, 1 hp   ::   Raise Dead
21   ::   Return to life, full hp, remove Stoning   ::   Restore Flesh
22   ::   Return to life, full hp, remove Rocked   ::   Resurrect
23   ::   Return to life, 1 hp   ::   Unused
24   ::   Return to life, 1 hp   ::   Unused
25   ::   Return to life, 1 hp   ::   Unused
26   ::   ?   ::   Unused â€“ No effect
27   ::   ?   ::   Unused â€“ No effect
28   ::   ?   ::   Unused â€“ No effect
29   ::   ?   ::   Unused â€“ No effect
30   ::   Unlock chest   ::   Charm of Opening
31   ::   Unlock door   ::   Unused â€“ No effect
32   ::   Unlock anything   ::   Unused â€“ No effect
33   ::   ?   ::   Unused â€“ No effect
34   ::   ?   ::   Unused â€“ No effect
35   ::   ?   ::   Unused â€“ No effect
36   ::   ?   ::   Unused â€“ No effect
37   ::   ?   ::   Unused â€“ No effect
38   ::   ?   ::   Unused â€“ No effect
39   ::   ?   ::   Unused â€“ No effect
40   ::   Increases bind level   ::   Control
41   ::   Increases bind level   ::   Restrain
42   ::   Increases bind level   ::   Domination
43   ::   ?   ::   Unused â€“ No effect
44   ::   ?   ::   Unused â€“ No effect
45   ::   ?   ::   Unused â€“ No effect
46   ::   ?   ::   Unused â€“ No effect
47   ::   ?   ::   Unused â€“ No effect
48   ::   ?   ::   Unused â€“ No effect
49   ::   ?   ::   Unused â€“ No effect
50   ::   Adds 95 resist   ::   Resist spells
51   ::   Adds 95 resist   ::   Resist spells
52   ::   Adds 95 resist   ::   Resist spells
53   ::   Adds 95 resist   ::   Resist spells
54   ::   Adds 95 resist   ::   Resist spells
55   ::   Adds 95 resist   ::   Resist spells
56   ::   Adds 95 resist   ::   Resist spells
57   ::   Adds 95 resist   ::   Resist spells
58   ::   Adds 95 resist   ::   Resist spells
59   ::   Adds 95 resist   ::   Resist spells
60   ::   Adds 95 resist   ::   Resist spells
61   ::   ?   ::   Unused â€“ No effect
62   ::   ?   ::   Unused â€“ No effect (didn't test)
63   ::   ?   ::   Unused â€“ No effect (didn't test)
64   ::   ?   ::   Unused â€“ No effect (didn't test)
65   ::   ?   ::   Unused â€“ No effect (didn't test)
66   ::   ?   ::   Unused â€“ No effect (didn't test)
67   ::   ?   ::   Unused â€“ No effect
68   ::   ?   ::   Unused â€“ No effect (didn't test)
69   ::   ?   ::   Unused â€“ No effect (didn't test)
70   ::   ?   ::   Unused â€“ No effect (didn't test)
71   ::   ?   ::   Unused â€“ No effect (didn't test)
72   ::   ?   ::   Unused â€“ No effect (didn't test)
73   ::   ?   ::   Unused â€“ No effect (didn't test)
74   ::   ?   ::   Unused â€“ No effect
75   ::   Only affects Humanoids   ::   Charm spells
76   ::   Only affects Clean-Ups   ::   Charm spells
77   ::   Only affects Demons   ::   Charm spells
78   ::   Only affects Devils   ::   Charm spells
79   ::   Only affects Elementals   ::   Charm spells
80   ::   Only affects Reptiles   ::   Charm spells
81   ::   Only affects Dragons   ::   Charm spells
82   ::   Only affects Animals   ::   Charm spells
83   ::   Only affects Insects   ::   Charm spells
84   ::   Only affects Undead   ::   Charm spells
85   ::   Only affects Water-Dwellers   ::   Charm spells
86   ::   Only affects Giants   ::   Charm spells
87   ::   Only affects Mythicals   ::   Charm spells
88   ::   Only affects Lycanthropes   ::   Charm spells
89   ::   Only affects Thieves   ::   Charm spells
90   ::   Only affects Mages   ::   Charm spells
91   ::   Only affects Warriors   ::   Charm spells
92   ::   Only affects Indigini   ::   Charm spells
93   ::   â€œOnly affects sâ€   ::   Unused
94   ::   ?   ::   Unused â€“ No effect (didn't test)
95   ::   ?   ::   Unused â€“ No effect (didn't test)
96   ::   ?   ::   Unused â€“ No effect (didn't test)
97   ::   ?   ::   Unused â€“ No effect (didn't test)
98   ::   ?   ::   Unused â€“ No effect (didn't test)
99   ::   ?   ::   Unused â€“ No effect (didn't test)