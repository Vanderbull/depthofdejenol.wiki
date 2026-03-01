To implement this status system in your project, follow this guide formatted for your GitHub documentation.
Status Effect System Guide

This system uses a bitwise flag approach to allow characters to have multiple simultaneous statuses (e.g., being both Poisoned and Blinded). It relies on Qt's QFlags for type-safety and the GameStateManager for central coordination.
1. Constants Configuration (GameConstants.h)

The core of the system is the EntityStatus enum. Each value is a power of two to allow bitwise combinations.
C++

namespace GameConstants {
    enum EntityStatus {
        Normal    = 0,
        Poisoned  = 1 << 0,
        Blinded   = 1 << 1,
        OnFire    = 1 << 2,
        Alive     = 1 << 3
    };
    // EntityStatuses is the 'container' type that holds multiple flags
    Q_DECLARE_FLAGS(EntityStatuses, EntityStatus)
}
// This enables the use of operators like | and |=
Q_DECLARE_OPERATORS_FOR_FLAGS(GameConstants::EntityStatuses)

2. Character Integration (character.h)

The Character struct uses the EntityStatuses type to store current effects.
C++

struct Character {
    // Stores all active status effects
    GameConstants::EntityStatuses status = GameConstants::Normal;
    
    // ... basic info (name, hp, etc.)
};

3. Manager Implementation (GameStateManager.h/cpp)

The GameStateManager provides a synchronized way to modify these values and notify the UI.
Header Declaration
C++

// GameStateManager.h
QString statusKey(GameConstants::EntityStatus effect) const;
void setCharacterStatus(int index, GameConstants::EntityStatus effect, bool active);
bool hasCharacterStatus(int index, GameConstants::EntityStatus effect) const;

Source Implementation
C++

// GameStateManager.cpp

// Maps enums to string keys for the registry/save system
QString GameStateManager::statusKey(GameConstants::EntityStatus effect) const {
    switch(effect) {
        case GameConstants::Poisoned: return "status_poisoned";
        case GameConstants::Blinded:  return "status_blinded";
        case GameConstants::OnFire:   return "status_onfire";
        case GameConstants::Alive:    return "isAlive";
        default: return "status_unknown";
    }
}

void GameStateManager::setCharacterStatus(int index, GameConstants::EntityStatus effect, bool active) {
    if (index < 0 || index >= m_PC.size()) return;

    if (active) {
        m_PC[index].status |= effect; // Set the bit
    } else {
        m_PC[index].status.setFlag(effect, false); // Clear the bit
    }
    
    // Notify UI elements to refresh
    emit gameValueChanged("party_status_updated", index);
}

4. Usage Examples
Applying an Effect
C++

// Poison the second character in the party
GameStateManager::instance()->setCharacterStatus(1, GameConstants::Poisoned, true);

Checking an Effect
C++

// Check if character 0 is currently blinded
if (GameStateManager::instance()->hasCharacterStatus(0, GameConstants::Blinded)) {
    // Reduce accuracy logic...
}

Checking for "Normal" State
C++

// If the status is exactly Normal (0), they have no negative effects
if (m_PC[index].status == GameConstants::Normal) {
    // Character is healthy
}

5. UI Synchronization

Whenever setCharacterStatus is called, it emits gameValueChanged("party_status_updated", index). Your UI dialogs should connect to this signal to update status icons or health bars in real-time.