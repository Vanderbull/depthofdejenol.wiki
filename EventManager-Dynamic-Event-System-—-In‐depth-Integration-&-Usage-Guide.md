EventManager Dynamic Event System — In-depth Integration & Usage Guide
1. Overview

EventManager is a singleton service designed to load, manage, and trigger dynamic game events (such as dungeon ambushes, special town happenings, NPC requests) based on player actions and game state.
It is fully integrated with Qt signals/slots for interactive response.

    Events are loaded via JSON data files (events.json).
    An event defines a trigger (string), description, effect (string code), and may have additional custom data (extraData).
    Game code "notifies" the EventManager of game happenings by calling its update(trigger, context) method.
    If any event with a matching, untriggered trigger exists, it is marked as activated, and an eventTriggered(event) signal is emitted.
    UI/game systems can react to this event using Qt's signal/slot system.

2. Event Structure

Each event is a JSON object with the following fields:
JSON

{
  "id": "dungeon_ambush_lvl5",
  "type": "Dungeon",                    // Can be any category string
  "description": "You've been ambushed by orcs on Level 5!",
  "trigger": "ENTER_LEVEL_5",           // String trigger keyword
  "effect": "SPAWN_MONSTER",            // String code; your game interprets this
  "extraData": {"monsterType": "Orc", "count": 3},
  "resolved": false
}

    trigger: a string identifier you use when calling EventManager::update(), e.g., "VISIT_BANK", "ENTER_LEVEL_5".
    effect: a string used by your game to run special effects, e.g., spawn creatures, start a cutscene, block access, etc.
    extraData: a JSON object for any required parameters.

3. Adding EventManager to Your Project
A. Add Files

    Place both EventManager.h and EventManager.cpp in a folder in your project (e.g., src/event/).
    (Optional but recommended) Place your event data file(s) in a known location such as data/events.json.

B. Add to .pro File
QMake

SOURCES += src/event/EventManager.cpp
HEADERS += src/event/EventManager.h

4. Loading Your Event Data

Call EventManager::instance()->loadEvents(pathToJson); early in your application (e.g., after resource/game data loading, before main menu or first map load):
C++

// Example in your main window/game controller constructor:
EventManager::instance()->loadEvents("data/events.json");

5. Triggering/Updating Events

When a major gameplay action occurs (party enters a dungeon level, player visits a facility, etc.), notify the manager:
C++

void DungeonDialog::enterLevel(int level) {
    // ... your existing level-up logic ...
    QString trigger = QString("ENTER_LEVEL_%1").arg(level);
    QJsonObject context; // optional: fill with party, player, map, etc.
    EventManager::instance()->update(trigger, context);
}

6. Responding to Triggered Events (UI Integration)

Any QObject (e.g. dialogs, game controllers) can react to events by connecting to the eventTriggered signal:
C++

connect(EventManager::instance(), &EventManager::eventTriggered,
        this, &YourClass::onEventTriggered);

// Typical slot implementation:
void YourClass::onEventTriggered(const GameEvent& event) {
    // Display notification to user
    QMessageBox::information(this, tr("Game Event!"), event.description);

    // Handle effect string as needed
    if (event.effect == "SPAWN_MONSTER") {
        // spawn monsters using event.extraData
    } else if (event.effect == "DISABLE_SERVICE") {
        // disable shop, etc.
    }
    // Add more as needed
}

7. Example Usage in a Game UI

Dungeon Level Example
C++

// In DungeonDialog.cpp:
void DungeonDialog::enterLevel(int level) {
    QString trigger = QString("ENTER_LEVEL_%1").arg(level);
    EventManager::instance()->update(trigger);
    // ...rest of level entry logic
}

void DungeonDialog::onEventTriggered(const GameEvent& event) {
    if (event.type == "Dungeon") {
        QMessageBox::information(this, tr("Dungeon Event!"), event.description);
        // effect...
    }
}

Bank Visit Example
C++

// In BankDialog.cpp:
void BankDialog::onBankOpened() {
    EventManager::instance()->update("VISIT_BANK");
    // ...
}

8. Custom Event Effects

While EventManager emits a generic effect string, your code interprets and acts on it. You can:

    Call spawn routines (SPAWN_MONSTER)
    Start cutscenes (PLAY_CUTSCENE)
    Enable/disable shop/area (DISABLE_SERVICE)
    Award unique items, gold, lore entries

You can add extra custom event fields to extraData for further flexibility.
9. Saving Event State

Events are marked resolved once triggered (for one-shots).
If you want persistent event state across game loads, add code to serialize/deserialize the m_allEvents and/or m_activeEvents vector in your main save system.
10. Modding/Extensibility

    The JSON event file can be edited by users to add new events, effects, or triggers.
    Document your supported effect codes and trigger conventions for modders.

11. Best Practices

    Use descriptive, unique trigger strings.
    Watch for race conditions if you have multiple events with the same trigger.
    Use signals/slots for decoupled, robust code.
    Register your custom struct with Qt meta-type system for queued connections (Q_DECLARE_METATYPE(GameEvent)).

12. Example events.json
JSON

[
  {
    "id": "dungeon_ambush_lvl5",
    "type": "Dungeon",
    "description": "You are suddenly ambushed by monsters on Level 5!",
    "trigger": "ENTER_LEVEL_5",
    "effect": "SPAWN_MONSTER",
    "extraData": {"monsterType": "Orc", "count": 3},
    "resolved": false
  },
  {
    "id": "bank_robbery",
    "type": "Town",
    "description": "The Bank is closed due to a robbery!",
    "trigger": "VISIT_BANK",
    "effect": "DISABLE_SERVICE",
    "extraData": {},
    "resolved": false
  }
]

13. Troubleshooting

Linker errors: Did you add both .cpp and .h to your build system?
Signal not received: Is your slot signature correct? Did you use Q_OBJECT?
No events loaded: Is your JSON file path correct and valid?

If you follow these steps, you will have a robust, flexible, and easily extensible game event system.
If you need more specialized integration, advanced usage, or sample files for any part, just ask!