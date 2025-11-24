Void is a RuneScape private game server emulating Janurary 2011 (revision 634).

It's designed to be fast, lighweight and easy to write content for, a modern base that anyone can use.

> [!WARNING]
> Some guides aren't up-to-date as Void is current undergoing some big changes regarding content scripts

# For Players

* [Playing the game](installation-guide)
* [How do I make myself admin?](player-rights#modifying-rights)
* [How do I spawn items?](commands#item)
* [How do I enter commands?](commands)

# For Developers

## Setup
* [Developer Setup](https://github.com/GregHib/void#development)
* [Contributing guidelines](https://github.com/GregHib/void/blob/main/CONTRIBUTING.md)

## Guidelines

* [Philosophy](philosophy)
* [String Ids](string-identifiers)

## Writing your own content

#### Basic concepts
* [Scripts](scripts)
* [Entities](entities)
* [Interactions](interaction)
* [Interfaces](interfaces)
* [Dialogues](dialogues)
* [Inventories](inventories)
  * [Transactions](transactions)
  * [Adding shops](shops)
* [Definitions and Config files](definitions)

#### Data
* [Variables](character-variables)
* [Clocks](clocks)
* [Timers](timers)
* Sounds
* Teleports

#### Advanced concepts
* [Queues](queues)
* [Combat](combat-scripts)
  * [Combat lifecycle](combat-lifecycle)
* [Monster Drops](drop-tables)
* [Instances](instances)
* [Hunt Modes](hunt-modes)
* [Events](events)
* Item Charges & Degrading
* Movement Modes
* [Database Storage](storage)
* Delta's
* Drops and variables

## Guides

* [How do I update my fork?](rebase)
* [Creating a Script](https://github.com/GregHib/void/wiki/scripts#creating-a-script)
* [Adding an npc](entities#adding-npcs)
* [Adding an object](entities#adding-object)
* [Adding a item spawn](entities#adding-floor-items)
* [Build your own client](client-building)
* [Build your own cache](cache-building)
* [Adding a shop](shops#adding-default-shops)
* [Save to PostgreSQL](storage#postgresql)
* [Save to MySQL](storage#driver-support)