# Advanced

## ID Spaces

ID Spaces define how assets are interpreted based on their ID.
You can't have two different assets with similar IDs in one ID Space.

| Asset type                 | ID Space             |
| -------------------------- | -------------------- |
| [Character](Character)     | Object               |
| [Dialogue](Dialogue)       | NPC                  |
| [Vendor](Vendor)           | NPC                  |
| [Quest](Quest)             | NPC, [Flags](#flags) |
| [Currency](Currency)       | *none*               |

## Flags

## Spawnpoints

Spawnpoint is set in DevKit within the game. To teleport player to spawnpoint or to spawn a vehicle on it you have to specify ID of a spawnpoint that you set inside of DevKit.

[Previous (Quests)](Quest)