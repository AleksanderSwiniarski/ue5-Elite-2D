# Elite 2D

**Elite 2D** is a 2D space-combat and mining prototype created as part of a university game development course at **Warsaw University of Technology**.

The project is inspired by the general gameplay fantasy of space sandbox games such as *Elite Dangerous*, but it is intentionally scoped as a **single-level technical demo** focused on core gameplay systems rather than full game content.

## Overview

The prototype puts the player in control of a small spacecraft that can switch between **combat** and **mining** modes. The gameplay loop revolves around navigating space, scanning and mining asteroids, collecting floating resources, managing limited cargo capacity, defending against hostile pirates, and docking at a station to sell resources and resupply.

The main goal of the project was to design and implement a compact but coherent gameplay slice demonstrating multiple interacting systems inside one playable level.

## Core Features

### Player ship systems
- 2D spacecraft movement with thrust, reverse, rotation, and strafing
- Mode switching between **Combat** and **Mining**
- Left and right ship tools depending on the currently selected mode
- Limited cargo capacity
- Health system
- Collision damage
- Ammo system for combat weapons

### Combat
- Pirate enemies that pursue the player and attempt to destroy the ship
- Combat mode with dedicated tools
- Kinetic rifle weapon
- Damage handling and health-based survival loop

### Mining
- Asteroids with randomly generated resource composition
- Mining mode with dedicated tools
- Mining laser
- Scanning drone used to analyze asteroid composition
- Resource extraction and floating metal pickup
- Cargo management with separate metal types:
  - Iron
  - Copper
  - Gold

### Resource and inventory gameplay
- Scoop mechanic used to collect floating materials
- Scoop affecting ship handling by slowing it down
- Limited inventory capacity: **50 kg**
- Resource storage by material type

### Station and docking
- Station with a randomly generated number of docked ships
- Docking request flow
- Assigned docking slot
- Requirement to approach the assigned slot at low speed and in the correct position
- Station interface for selling cargo and interacting with basic ship services

## Gameplay Loop

A typical gameplay session looks like this:

1. Fly through the level and locate asteroids
2. Scan an asteroid to check its composition
3. Switch to mining mode and extract resources
4. Scoop floating materials into cargo
5. Defend yourself from pirate ships when necessary
6. Travel back to the station
7. Request docking permission
8. Dock correctly in the assigned slot
9. Sell collected cargo and prepare for another run

## Controls

| Key / Mouse | Action |
|---|---|
| **W** | Thrust forward |
| **S** | Reverse |
| **A** | Rotate left |
| **D** | Rotate right |
| **Q** | Strafe left |
| **E** | Strafe right |
| **Tab** | Open cargo / ship inventory |
| **LMB** | Use left tool |
| **RMB** | Use right tool |
| **Z** | Request docking |

## Tools by Mode

### Combat Mode
- **Left tool:** Kinetic rifle

### Mining Mode
- **Left tool:** Mining laser
- **Right tool:** Scanning drone

## Project Scope

This project was developed as a **technical gameplay prototype**.
Its purpose was to explore and demonstrate:
- system-driven gameplay design,
- interactions between combat, mining, docking, and inventory systems,
- readable in-game UI and state switching,
- a complete playable loop inside a limited scope.

## Technical Notes

- Developed in **Unreal Engine 5**
- Created as a **Blueprint-only** project
- Built as a **single-level prototype**
- Focused on gameplay systems and functional implementation rather than content scale

## Media

### Gameplay Video

[![Watch the gameplay video](Docs/Gameplay_Start.png)](https://youtu.be/Ew-o1O7CIfA)

### Screenshots

![Docking / station view](Docs/Gameplay_Station_Docking.png)
![Station interface](Docs/Gameplay_Station_Screen.png)
![Mining scan view](Docs/Gameplay_Mining.png)
