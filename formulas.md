Ja jag jobbar på det.

You are asking for a comprehensive list of known Mordor: The Depths of Dejenol formulas that have been reverse-engineered by the community, beyond the Confinement logic we derived.

Since I cannot browse forums or community wikis directly, I must use the Google Search tool to find publicly shared and documented formulas for the game's core mechanics (like level-up experience, damage, or spell calculations).

I will perform a search for "Mordor The Depths of Dejenol formulas reverse engineered" and related queries. Ja jag jobbar på det.

The search confirms that a significant portion of Mordor: The Depths of Dejenol's formulas have been reverse-engineered and shared by the community. While the exact C++ code variables are often not published, the functional formulas are well-documented.

Here are the most important community-found formulas and mechanics:

1. Optimal Leveling Route (OLR) for Maximum HP 📈

The game's most famous reverse-engineered formula dictates that Hit Point (HP) gain is highest at low levels in certain guilds. By strategically switching guilds, a player can maximize their character's total HP.

The OLR Formula

The maximum HP gain is achieved by following this guild path to a minimum level (assuming max Constitution stat):

    Warrior up to Level 28.

Nomad up to Level 30.

Wizard up to Level 41.

Effect: This route maximizes the total HP gained in the early game, leading to characters with 300+ HP at low overall levels, which is crucial for surviving the deeper dungeon levels.

HP Gain Mechanics

The amount of HP gained on level-up is directly tied to the character's Constitution stat and the specific guild's base HP gain, which is highest for the Warrior, Nomad, and Wizard at these specific low levels.

HP Gain≈Guild Base HP+Constitution Bonus

2. Guild Experience Penalty Formula

A penalty is applied to the experience points needed to level up if a character belongs to more than two guilds.

Penalty Formula

Experience Needed∝Base Exp×Multiplier

    1 or 2 Guilds: Multiplier=1.0 (No penalty).

    3rd Guild and Beyond: Multiplier>1.0 (Increased experience required).

This mechanic forces players to specialize or pay a significant cost in leveling time for becoming a multi-class character.

3. Stat Increase Limit Formula (Tomes & Potions)

The game prevents characters from infinitely increasing their base stats using special items found in the dungeon (Tomes of Knowledge, Potions of Fitness, etc.).

Stat Increase Limit

A character can only raise a natural stat up to 5 points above that race's natural maximum for that specific attribute.

Max Stat=Race Max Stat+5

4. Companion Price Formula (As Analyzed) 💰

As we determined in our analysis, the fixed prices in the Confinement Center are an intentional mix of a weighted combat score and a hidden multiplier:
Price≈MType​×ECV

    ECV (Base Combat Value): A weighted sum of combat and hidden stats, with Defense and Hits having the highest weights.

    MType​ (Hidden Multiplier): A hard-coded constant tied to the monster's ID, making specific companions (like Clean-Up and Zombie) disproportionately expensive regardless of their raw stats.