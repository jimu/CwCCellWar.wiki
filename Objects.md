## Objects 

|Object|Description/Responsibilties|Attributes|Connections|
|-|-|-|-|
| Player | data | pid, name
| Node | data | nid, owner, rotation |  Players
| Unit Class | data | 
| Unit | data, MoveTo, Apply velocity to object | uid, owner, hits, location(nid), dest(nid). CLASS: maxhits, speed | Player, Node
| NodeManager | Node list<br>Calculate factions at nodes for combat | Node[] | Node
| UnitManager | Unit list | Unit[] | Unit
| GameManager |
| Tick | tracks seconds<br>Calc contested nodes<br>Ensure ships at contested nodes are firing<br>Reduce strength of capturing nodes<br>Change owenrship of nodes | FireQueue, Unit, NodeManager
| CombatUpdate | execute fire orders | check fireQueue every update | fireQueue, Unit
| FireQueue | maintains timed list of fire orders | timed list of units | Unit

## Responsibilities / Requirements

| Owner | Responsibility |
|-|-|
| Tick | Manage ticks
| Tick | determine is there is/isn't combat at a particular space
| FireQueue | queing units for firing 
| FireQueue/CombatUpdate | dequeing units for firing
| CombatUpdate | firing - if there are no targets at time of fire, remove unit from firing queue (or just dont re-add them)
| CombatUpdate | applying damage - target must be determined at time of firing, so don't precalc targets on tick
| CombatUpdate | eliminating units
| Tick | changing ownership of nodes
| Tick | Reduce strength of capturing nodes
