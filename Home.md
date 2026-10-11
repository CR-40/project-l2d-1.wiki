# Project L2D-1 Wiki

Welcome to the technical documentation for **Project L2D-1**, a 2D platformer built with Godot.

This wiki documents the game's architecture, gameplay systems, components, and development workflows.

## Architecture

The project is organised around entities and specialised gameplay systems. The goal is to keep responsibilities separated so that individual mechanics can be developed and maintained independently.

- **Entity System:** Represents gameplay entities and their components.
- **Ability System:** Manages abilities such as movement, jumping, dashing, and attacking.
- **Combat System:** Resolves attacks and applies damage.
- **Stats System:** Stores entity statistics and handles health changes.
- **Debug UI:** Helps inspect runtime state and diagnose problems.

## Development Documentation

- [Architecture Overview](Architecture-Overview)
- [Entity System](Entity-System)
- [Ability System](Ability-System)
- [Movement System](Movement-System)
- [Combat System](Combat-System)
- [Stats System](Stats-System)
- [Debug UI](Debug-UI)

## Documentation Status

This wiki is a work in progress. Pages will be updated as the architecture is inspected and documented.

**Documentation rule:** Distinguish implemented behaviour from planned designs and unfinished features. The wiki should describe the actual code, not just the intended architecture.