## Objects 

|Object|Description/Responsibilties|Attributes|Connections|
|-|-|-|-|
| Player | Data | pid, name
| Node | Data | nid, owner, rotation |  Players
| Unit Class | Data | 
| Unit | Data, MoveTo | uid, owner, hits, location(nid), dest(nid). CLASS: maxhits, speed | Player, Node
| NodeManager | Node list<br>Calculate factions at nodes for combat | Node[]
| UnitManager | Unit list | Unit[]
| GameManager |
| Tick | tracks seconds<br>Calc contested nodes<br>Ensure ships at contested nodes are firing | FireQueue, Unit, NodeManager
| CombatUpdate | execute fire orders | check fireQueue every update | fireQueue, Unit
| FireQueue | maintains timed list of fire orders

## Responsibilities / Requirements

| Owner | Responsibility |
|-|-|
| Tick | Manage ticks
|| determine is there is combat at a particular space
| FireQueue | queing units for firing 
| FireQueue | dequeing units for firing
| CombatUpdate | firing - if there are no targets at time of fire, remove unit from firing queue (or just dont re-add them)
| | applying damage - target must be determined at time of firing, so don't precalc targets on tick
| | eliminating units
| | changing ownership of nodes
