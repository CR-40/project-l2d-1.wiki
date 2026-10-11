<html><head></head><body><h1><span>Entity System</span></h1><p><span>The Entity System provides the shared foundation for gameplay entities in Project L2D-1.</span></p><p><span>Instead of implementing common behavior separately for every character, the project defines an </span><code><span>Entity</span></code><span> base class. The player extends this class and uses its shared functionality.</span></p><h2><span>File Location</span></h2><p><code><span>Scripts/Entity System/Entity.gd</span></code></p><h2><span>Class Overview</span></h2><p><span>The </span><code><span>Entity</span></code><span> class extends Godot's </span><code><span>CharacterBody2D</span></code><span>.</span></p><pre><code><span>class_name Entity
extends CharacterBody2D</span></code></pre><p><span>This gives entities access to Godot's character movement functionality, including collision-aware movement through </span><code><span>move_and_slide()</span></code><span>.</span></p><p><span>The class is intended to provide common functionality that specialized entities can reuse.</span></p><h2><span>Entity Components and References</span></h2><p><span>The </span><code><span>Entity</span></code><span> class exposes references to several other parts of the game:</span></p>
Reference | Purpose
-- | --
stats | Stores the entity's statistics using a BaseStats resource.
hitbox | References the entity's Area2D hitbox.
ability_manager | References the node responsible for managing abilities.
animator | References the entity's animator.

<p><span>These references allow the entity to coordinate with other systems without implementing all their functionality itself.</span></p><h2><span>Initialization</span></h2><p><span>During </span><code><span>_ready()</span></code><span>, the entity connects the </span><code><span>BaseStats.report_death</span></code><span> signal to its </span><code><span>die()</span></code><span> method.</span></p><p><span>It also creates an </span><code><span>AbilityManager</span></code><span> if one has not already been assigned.</span></p><p><span>This provides a fallback for entities that do not have an ability manager configured in advance.</span></p><h2><span>Damage Handling</span></h2><p><span>The entity provides a </span><code><span>take_damage(damage)</span></code><span> method.</span></p><p><span>Its responsibility is to reduce the entity's current health through the stats resource.</span></p><pre><code><span>func take_damage(damage):
    stats.health -= damage</span></code></pre><p><span>The stats resource handles the health change and emits the appropriate signals. If health reaches zero, it emits </span><code><span>report_death</span></code><span>, which is connected to the entity's death handler.</span></p><h2><span>Death Handling</span></h2><p><span>The </span><code><span>die()</span></code><span> method disconnects the death signal and calls </span><code><span>queue_free()</span></code><span>.</span></p><p><code><span>queue_free()</span></code><span> schedules the entity for removal from the scene tree.</span></p><p><span>This keeps the entity's removal behavior separate from the combat calculation that caused the damage.</span></p><h2><span>Relationship with the Player</span></h2><p><strong><span>File:</span></strong><span> </span><code><span>Prefabs/Player/player.gd</span></code></p><p><span>The player controller extends </span><code><span>Entity</span></code><span>.</span></p><pre><code><span>extends Entity</span></code></pre><p><span>Consequently, the player inherits the shared entity functionality instead of implementing its own independent damage, death, and component-reference systems.</span></p><p><span>The player script adds player-specific responsibilities, including:</span></p><ul><li><p><span>Reading and responding to gameplay input.</span></p></li><li><p><span>Requesting movement, jumping, dashing, and attacking abilities.</span></p></li><li><p><span>Managing the player's facing direction.</span></p></li><li><p><span>Updating abilities and performing character movement.</span></p></li></ul><h2><span>Relationship with Other Systems</span></h2><pre><code><span>flowchart TD
    Player["Player Controller"]
    Entity["Entity"]
    Stats["BaseStats Resource"]
    Manager["AbilityManager"]
    Combat["Combat System"]

    Player --&gt;|extends| Entity
    Entity --&gt;|references| Stats
    Entity --&gt;|references| Manager
    Combat --&gt;|applies damage through| Entity
    Stats --&gt;|signals death| Entity</span></code></pre><p><span>The combat system calculates damage and applies it to a target entity. The entity forwards the health change to its stats resource, and the stats resource signals when the entity dies.</span></p><h2><span>Design Notes</span></h2><ul><li><p><strong><span>Shared behavior:</span></strong><span> Common entity functionality lives in one base class.</span></p></li><li><p><strong><span>Composition:</span></strong><span> Statistics and ability management are handled by separate objects.</span></p></li><li><p><strong><span>Inheritance:</span></strong><span> The player reuses the entity foundation and adds player-specific behavior.</span></p></li><li><p><strong><span>Separation of concerns:</span></strong><span> Damage calculation belongs to combat, health management belongs to stats, and entity removal belongs to the entity's death handler.</span></p></li></ul><h2><span>Related Pages</span></h2><ul><li><p><a href="https://chatgpt.com/c/Architecture-Overview"><span>Architecture Overview</span></a></p></li><li><p><a href="https://chatgpt.com/c/Ability-System"><span>Ability System</span></a></p></li><li><p><a href="https://chatgpt.com/c/Combat-System"><span>Combat System</span></a></p></li><li><p><a href="https://chatgpt.com/c/Stats-System"><span>Stats System</span></a></p></li></ul><div><hr></div><p><em><span>This page documents the current entity implementation. Additional entity types and future component behavior should be documented when they are implemented.</span></em></p></body></html># Entity System

The Entity System provides the shared foundation for gameplay entities in Project L2D-1.

Instead of implementing common behavior separately for every character, the project defines an `Entity` base class. The player extends this class and uses its shared functionality.

## File Location

`Scripts/Entity System/Entity.gd`

## Class Overview

The `Entity` class extends Godot's `CharacterBody2D`.

```gdscript
class_name Entity
extends CharacterBody2D
```

This gives entities access to Godot's character movement functionality, including collision-aware movement through `move_and_slide()`.

The class is intended to provide common functionality that specialized entities can reuse.

## Entity Components and References

The `Entity` class exposes references to several other parts of the game:

| Reference | Purpose |
|---|---|
| `stats` | Stores the entity's statistics using a `BaseStats` resource. |
| `hitbox` | References the entity's `Area2D` hitbox. |
| `ability_manager` | References the node responsible for managing abilities. |
| `animator` | References the entity's animator. |

These references allow the entity to coordinate with other systems without implementing all their functionality itself.

## Initialization

During `_ready()`, the entity connects the `BaseStats.report_death` signal to its `die()` method.

It also creates an `AbilityManager` if one has not already been assigned.

This provides a fallback for entities that do not have an ability manager configured in advance.

## Damage Handling

The entity provides a `take_damage(damage)` method.

Its responsibility is to reduce the entity's current health through the stats resource.

```gdscript
func take_damage(damage):
    stats.health -= damage
```

The stats resource handles the health change and emits the appropriate signals. If health reaches zero, it emits `report_death`, which is connected to the entity's death handler.

## Death Handling

The `die()` method disconnects the death signal and calls `queue_free()`.

`queue_free()` schedules the entity for removal from the scene tree.

This keeps the entity's removal behavior separate from the combat calculation that caused the damage.

## Relationship with the Player

**File:** `Prefabs/Player/player.gd`

The player controller extends `Entity`.

```gdscript
extends Entity
```

Consequently, the player inherits the shared entity functionality instead of implementing its own independent damage, death, and component-reference systems.

The player script adds player-specific responsibilities, including:

- Reading and responding to gameplay input.
- Requesting movement, jumping, dashing, and attacking abilities.
- Managing the player's facing direction.
- Updating abilities and performing character movement.

## Relationship with Other Systems

```mermaid
flowchart TD
    Player["Player Controller"]
    Entity["Entity"]
    Stats["BaseStats Resource"]
    Manager["AbilityManager"]
    Combat["Combat System"]

    Player -->|extends| Entity
    Entity -->|references| Stats
    Entity -->|references| Manager
    Combat -->|applies damage through| Entity
    Stats -->|signals death| Entity
```

The combat system calculates damage and applies it to a target entity. The entity forwards the health change to its stats resource, and the stats resource signals when the entity dies.

## Design Notes

- **Shared behavior:** Common entity functionality lives in one base class.
- **Composition:** Statistics and ability management are handled by separate objects.
- **Inheritance:** The player reuses the entity foundation and adds player-specific behavior.
- **Separation of concerns:** Damage calculation belongs to combat, health management belongs to stats, and entity removal belongs to the entity's death handler.

## Related Pages

- [[Architecture Overview](https://chatgpt.com/c/Architecture-Overview)](Architecture-Overview)
- [[Ability System](https://chatgpt.com/c/Ability-System)](Ability-System)
- [[Combat System](https://chatgpt.com/c/Combat-System)](Combat-System)
- [[Stats System](https://chatgpt.com/c/Stats-System)](Stats-System)

---

*This page documents the current entity implementation. Additional entity types and future component behavior should be documented when they are implemented.*