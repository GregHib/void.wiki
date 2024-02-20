Entity is a broad category for everything that exists in the game world, with a second sub-category `Character` for Player and NPC entities that can move. The main Entity types are:

* Blue - Players
* Green - NPCs (Non-Player Characters)
* Orange - Objects (GameObjects)
* Purple - Floor items

![Screenshot 2024-02-20 171650](https://github.com/GregHib/void/assets/5911414/268ba82d-be17-4b0e-b3ca-e52e37f8e152)

> [!NOTE]
> Item's are considered a part of interfaces not entities, for more info see [Inventories](inventories).


# Players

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
| Viewport | A store of the entities in the visibile surrounding area. |
| Body | The players appearance with/without equipment. |
| Visuals | The players general appearance. |
| Instructions | Instructions send by the Client or Bot controller. |
| Options | Possible interactions other entities can have with this player. |
| [Interfaces](interfaces) | All the [Interfaces](interfaces) the player's Client currently has opened. |
| Collision | Strategy for how the player can move about the game world. |
| [ActionQueue](queues) | List of [Queues](queues) currently in progress for the player. |
| [Soft Timer](timers) | [Timers](timers) that are current counting down for the player. |
| [Timers](timers) | Pausable [Timer](timers) that is counting down for the player. |
| Steps | List of tiles the player plans on walking to in the future. |


## Bots

As Void is not currently hosted online and have other people playing it suppliments players with a number of bot controlled players to make the world feel more alive and active even when playing offline and locally.

# Non-Player Characters

# Game Objects

# Floor Items
