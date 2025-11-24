Players are the characters controlled by people, they are used to explore the world, interact with other entities, and hold information about what they have collected and accomplished so far.


Player Data includes:

| Data | Description |
|---|---|
| Account name | The username used to log into the game. |
| Password hash | Encrypted value used to verify a correct password. |
| Index | The number between 1-2048 a particular player is in the current game world. |
| Tile | The current position of the player represented as an x, y, level coordinate. |
| [Inventory](inventories) | Various stores of Items from equipment to shops. |
| [Variables](character-variables) | Progress and tracking data for all types of content. |
| Experience | Progress gained in skilling towards a Level. |
| Levels | Boundaries of skilling experience which unlock new content. |
| Friends | List of befriended players that can be messaged directly. |
| Ignores | List of players who's messages will be hidden. |
| Client | The network connection between the persons Game Client and the game server. |
| Viewport | A store of the entities in the visible surrounding area. |
| Body | The players appearance with/without equipment. |
| Mode | The players current style of movement. |
| Visuals | The players general appearance. |
| Instructions | Instructions send by the Client or Bot controller. |
| Options | Possible interactions other entities can have with this player. |
| [Interfaces](interfaces) | All the [Interfaces](interfaces) the player's Client currently has opened. |
| Collision | Strategy for how the player can move about the game world. |
| [ActionQueue](queues) | List of [Queues](queues) currently in progress for the player. |
| [Soft Timer](timers) | [Timers](timers) that are always counting down for the player. |
| [Timers](timers) | Pause-able [Timers](timers) that are counting down for the player. |
| Steps | List of tiles the player plans on walking to in the future. |