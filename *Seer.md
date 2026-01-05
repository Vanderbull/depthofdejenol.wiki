1. Purpose of the Seer

The Seer is primarily used to track down things that aren't immediately visible on your map. It has three main functions:

    Locating Characters: Finding party members who are lost or "disappeared" in the dungeon.

    Locating Quest Monsters: Finding specific creatures you’ve been tasked to kill.

    Locating Items: Finding specific items that monsters may be carrying or that are required for a quest.

2. How the Search Works

When you ask the Seer to search for an item, the process generally follows these steps:

    The Cost: You must pay a fee in gold to use the service.

    The Input: You specify the name of the item (or creature) you are looking for.

    The Result: If successful, the Seer provides you with the coordinates (Level, X, and Y) where the item or the creature carrying it can be found.

3. Limitations and "Jank"

While the manual describes the Seer as a powerful tool for questing, experienced players often find it frustrating for a few reasons:

    Unreliability: In many versions of the game, players report that the Seer often fails to find anything or gives vague results, leading some to consider him "generally useless" unless you are on a very specific quest.

    Movement: If you are searching for an item held by a monster, remember that monsters move. By the time you reach the coordinates provided, the creature may have wandered to a different part of the floor.

    Library Dependency: It is often easier to use the Library of Knowledge first. The Library stores info on every item and monster you’ve encountered; if you are on a quest to find a specific item, the Library may tell you which type of monster carries it, making it easier to hunt without paying the Seer.

Pro-Tip for Item Hunting

If you are looking for rare loot rather than a quest item, searching for Lairs is usually more effective. Monsters in lairs have a much higher chance of dropping high-quality equipment compared to random encounters.


The game treats characters, monsters, and items as distinct data entries with real-time coordinates. Here is how that "search" logic functions behind the scenes:
1. The Variable Match (Exact String Lookup)

The Seer does not "search" by category; he searches by Exact Item Name.

    When you type in a name, the game scans the current state of the entire 15-level dungeon.

    If you type "Sword" but the item is actually "Iron Sword," the algorithm returns a null result (failure).

    The Check: The game looks for an instance of that specific Item ID currently existing on any tile or within any monster's inventory.

2. The Success Probability (The "Luck" Check)

The Seer is notoriously unreliable because the game applies a probability modifier to the result. The search isn't guaranteed to succeed even if the item exists.

    The Level Modifier: The deeper the item is in the dungeon, the higher the "interference." The game applies a penalty to the success roll based on the item's depth (Level 1 vs. Level 15).

    The Identity Modifier: Items held by a monster (not yet dropped) have a lower base discovery chance than items dropped on the floor (like those left by a dead party).

3. Coordinate Generation

If the probability check passes, the algorithm pulls the Z,X,Y coordinates from the object's data packet:

    Z: The Level (1–15).

    X/Y: The specific tile on the 32×32 or 64×64 grid.

    The "Vague" Result: In some failure states, the algorithm is designed to return only the Level (Z) but not the exact tile, representing the Seer "sensing" a presence but being unable to pinpoint it.

4. The "Movement" Conflict

Because Mordor is a persistent world, the algorithm only provides a snapshot in time.

    If the item is in a monster's inventory, and that monster is part of a "wandering" group, the monster will move every few seconds of game time.

    By the time you walk from the City to Level 10, the X,Y coordinates provided by the Seer are likely already obsolete.

Why the Seer "Fails" Frequently

Most players feel the Seer is broken because of the Item Despawn/Spawn Logic:

    Unique Items: If a unique item hasn't spawned yet, the Seer cannot find it.

    Lairs: Items inside "Lairs" (fixed monster spawns) are often shielded from the Seer's search algorithm until the Lair is triggered or the monster moves out of it.