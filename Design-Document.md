# Pitch

CelWar reenacts the Battle of Cowshed at Manor Farm and subsequent explosive Assault on Animal Farm Windmill.  Humans and 

# Summary

A simple cell war type game.   It is played by two or more players or ai's. The components of the game are **nodes** and **units** played on an otherwise empty map.

Each scene is a map containing objective nodes that can be captured by players.  Once captured, the objective births new armies.  You capture nodes by being the only player with armies at the node. Armies of opposing players at a node automatically battle by attrition.

A player wins by capturing all the nodes on the map.

# Project Concept

## Player Control

Player uses the mouse to select one or more nodes, similar to the Unity editor
- single click - select a node
- shift-click - add node to selection
- drag - select contents of box
- shift-drag - add contents of box to selection
- shift-click selected node - remove node from selection
- right-click node - send selection to objective
- number keys - set dispatch percentage to 10x key (1 = send 10% of units, 9 = send 90% of units, 0 = send 100% of units

# Sound and Effects

- click sound when selecting
- click2 sound when sending units
- particle effects when battling
- good sound when node captured
- bad sound when node lost

# Mechanics
- quantity of units regularly increases at all uncontested nodes
- units orbit nodes when not moving
- units have a move speed
- nodes have an attrition speed
- numerically superior forces inflict more damage and suffer less damage
- defending nodes have an advantage
- units cannot be recalled while in transit
- units can be selected for retreat once in battle

## UI
- report player node and unit quantities
- report player unit income
- Start screen
- Win screen
- Lose screen
- Stage screen

# Optional Features
- multiple unit types
- animal farm theme - humans vs animals, unit and node graphics
- multiplayer

