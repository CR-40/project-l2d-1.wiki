# Architecture Overview

Project L2D-1 is a 2D platformer built with Godot. Its gameplay code is divided into systems that handle entities, abilities, combat, and statistics.

The architecture aims to separate player input, individual gameplay abilities, entity state, and combat resolution so that mechanics can be developed independently.

## High-Level Architecture

```mermaid
flowchart TD
    Player["Player Controller"]
    Entity["Entity System"]
    Manager["Ability Manager"]
    Abilities["Gameplay Abilities"]
    Combat["Combat System"]
    Stats["Stats System"]
    Debug["Debug UI"]

    Player --> Entity
    Player --> Manager
    Manager --> Abilities
    Abilities --> Manager
    Manager --> Combat
    Entity --> Stats
    Combat --> Stats
    Debug -.-> Player
```

This diagram represents the main systems and their intended relationships. It is a simplified overview, not a complete runtime call graph.

## Core Systems

### 1. Entity System

**Location:** `Scripts/Entity System/Entity.gd`

The `Entity` class extends `CharacterBody2D` and provides shared functionality for game entities.

Its responsibilities include:

- Holding references to statistics, a hitbox, an ability manager, and an animator.
- Handling incoming damage.
- Responding to death by removing the entity from the scene.

The player controller extends `Entity`, allowing it to reuse this shared functionality.

### 2. Ability System

**Location:** `Scripts/Abilites System/`

The ability system separates gameplay mechanics into individual ability nodes.

Important files:

- `abilitity.gd`: Base class for abilities.
- `ability_manager.gd`: Initializes and manages ability nodes.
- `move_abilty.gd`: Movement ability.
- `jump_ability.gd`: Jump ability.
- `dash_ability.gd`: Dash ability.
- `attacks_ability.gd`: Attack ability.

The `AbilityManager` initializes child nodes that extend `Ability`, registers them by name, processes their updates, and dispatches execution requests.

This allows the player controller to request an ability by name rather than directly implementing every mechanic.

### 3. Combat System

**Location:** `Scripts/Combat System/combat_system.gd`

The combat system contains the attack-resolution logic.

Its `resolve()` method receives an `AttackContext`, obtains the attacker's attack statistic and the target's defense statistic, calculates damage, and applies that damage to the target.

The ability manager also exposes an `attack_resolution_requested` signal, providing a signal-based connection point for attack resolution.

### 4. Stats System

**Location:** `Scripts/Stats System/stats.gd`

The `BaseStats` resource stores statistics such as:

- Base health
- Current health
- Attack
- Defense

It also emits signals when health changes, decreases, increases, or reaches zero.

Keeping statistics in a resource separates numerical character data from the entity's movement and combat behavior.

### 5. Player Controller

**Location:** `Prefabs/Player/player.gd`

The player controller coordinates gameplay during `_physics_process()`.

Its current responsibilities include:

- Requesting jump, movement, dash, and attack abilities.
- Updating the ability manager.
- Handling facing direction.
- Calling `move_and_slide()` to perform character movement.

The individual abilities handle their own mechanics, while the player controller coordinates when they are requested.

### 6. [Debug UI](https://chatgpt.com/c/Debug-UI)

**Location:** `Scripts/debug_ui.gd`

The project includes a debug UI script intended to help inspect gameplay state while testing.

See [Debug UI](Debug-UI) for its documented structure and runtime information.

## Runtime Flow

A simplified view of the player update cycle:

1. The player controller checks gameplay input and issues ability requests.
2. The ability manager dispatches requests to registered abilities.
3. The ability manager processes its registered abilities.
4. The player controller calls `move_and_slide()`.

Combat follows a separate resolution path when an attack is resolved. The stats system tracks health changes and signals death when health reaches zero.

## Design Principles

- **Separation of responsibilities:** Entities, abilities, combat, and stats have distinct roles.
- **Reusable mechanics:** Individual ability nodes can be managed through a common base class.
- **Signal-based communication:** Signals provide a way to communicate events between systems.
- **Inspectable behavior:** Debugging tools help developers observe runtime state.

## Related Pages

- [[Entity System](https://chatgpt.com/c/Entity-System)](Entity-System)
- [[Ability System](https://chatgpt.com/c/Ability-System)](Ability-System)
- [[Movement System](https://chatgpt.com/c/Movement-System)](Movement-System)
- [[Combat System](https://chatgpt.com/c/Combat-System)](Combat-System)
- [[Stats System](https://chatgpt.com/c/Stats-System)](Stats-System)
- [[Debug UI](https://chatgpt.com/c/Debug-UI)](Debug-UI)

---

*This page describes the architecture currently identified in the project. Planned features and unfinished integrations should be documented separately from implemented behavior.*