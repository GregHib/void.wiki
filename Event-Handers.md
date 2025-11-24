The [Script interface](scripts) provides a wide range of helper methods to subscribe to [events](events) emitted by the game engine and are the primary way of adding content to the game.

There are handlers for everything from spawning entities to eating items, this page will cover some of the most common, the full list list of methods with documentation can be found inside the parents of [Script.kt](https://github.com/GregHib/void/blob/9c82412c374ced55dbcce337e34de8815e7bb9d2/engine/src/main/kotlin/world/gregs/voidps/engine/Script.kt#L43).

## Basic Handler

Let's start with a basic event `playerSpawn`, like the name implies this event is triggered when a player first logs in:

```kotlin
class HelloWorld : Script {
    init {
        playerSpawn {
            message("Welcome to Void.")
        }
    }
}
```

This is an example of an inline handler, for longer handlers it's recommended to extract content into it's own method.


```kotlin
class HelloWorld : Script {
    init {
        playerSpawn(::spawn)
    }

    fun spawn(player: Player) {
        player.message("Welcome to Void.")
    }
}
```

For now on you can assume all examples are inside a [Script](script)'s `init {}` method.


## Handler parameters

Some methods require parameters, like `npcSpawn` requires the id of the npc.

```kotlin
npcSpawn("sheep") {
    say("Baa!")
}
```

Theses ids often can be wildcards to match more than one id at a time, for more info see [Wildcards](wildcards)

```kotlin
npcSpawn("cow_*") {
    softTimers.start("eat_grass")
}
```

## Handler Scope

Event handlers are often in the scope of the [Entity](entities) they are produced by. This is best explained with the following example:
```kotlin
npcSpawn("sheep") {
    say("Baa!") // npc.say("Baa!")
}

playerSpawn {
    say("Baa!") // player.say("Baa!")
}
```

Note: by default [Interfaces](interfaces) are scoped to a [Player](player)

```kotlin
interfaceOption("Yes", "quest_intro:startyes_layer") {
}
```

## Interactions

An [interaction](interaction) is an event that occurs between two different entities, these are split into `operate` and `approach` categories depending on distance.

The most basic interactions are players interacting with a target:

```kotlin
npcOperate("Talk-to", "doric") {
}

objectOperate("Steal-cowbell", "dairy_cow") {
}
```

There are also using an item or interface onto a target:

```kotlin
itemOnNPCOperate("wool", "fred_the_farmer_lumbridge") {
}
```

And there are equivalent for npc source interactions too e.g. an npc taking an item instead of a player:

```kotlin
npcOperateFloorItem("Take") {
}
```

## Interfaces

The primary interface interactions are clicking, opening and closing. Interface id's follow a `interface:component` format

```kotlin
interfaceOpened("bank") {
}

interfaceClosed("price_checker") {
}

interfaceOption("Show rewards", "quest_intro:hidden_button_txt") {
}
```

## Inventories

Inventory updates like interfaces are also scoped to a player, the most common two are used to monitor when items are added or removed

```kotlin
itemAdded("logs", "inventory") {
}

itemRemoved("cowhide", "inventory") {
}
```

## Timers

[Timers](timers) have a start, stop and tick event

```kotlin
timerStart("poison") {
   30 // Game Ticks until next call
}

timerTick("poison") {
    Timer.CONTINUE
}

timerStop("poison") {
}
```



And there are many more like adding a boost when consuming an item use `consume`:

```kotlin
consume("cup_of_tea") { player ->
    player.levels.boost(Skill.Attack, 3)
}
```


It really depends on what content you want to write. It is recommended you look at [existing scripts](https://github.com/GregHib/void/tree/main/game/src/main/kotlin/world/gregs/voidps/world) similar to the content you want to make in order to discover functions to use and get started quickly.


Here's a few common ones:

| Function name | Example usage |
|---|---|
| [Spawn](entities) | `worldSpawn {}`, `playerSpawn { player -> }`, `npcSpawn { npc -> }` |
| Move | `move { player -> }`, `npcMove { npc -> }` |
| [Interface](interfaces) Option | `interfaceOption("Open", "task_list", "task_system") {}` |
| [Interface](interfaces) Opened | `interfaceOpen("price_checker") { player -> }` |
| [Interface](interfaces) Closed | `interfaceClose("clan_chat_setup") { player -> }` |
| [NPC Option](interaction) | `npcOperate("Talk-to", "aubury") {}`, `npcApproach("Collect", "banker*") {}` |
| Commands | `command("test") {}`, `modCommand("players") {}`, `adminCommand("master") {}` |
| [Timer](timers) Start | `timerStart("overload") { player: Player -> }`, `npcTimerStart("eat_grass") { npc -> }` |
| [Timer](timers) Tick | `timerTick("overload") { player: Player -> }`, `npcTimerTick("eat_grass") { npc -> }` |
| [Timer](timers) Stop | `timerStop("overload") { player: Player -> }`, `npcTimerStop("eat_grass") { npc -> }` |
| Variable set | `variableSet("attack_style", "long_range") { player -> }` |
| Item added | `itemAdded("avas_*", EquipSlot.Cape, "worn_equipment") { player -> }` |
| Item removed | `itemRemoved("staff_of_light*", EquipSlot.Weapon, "worn_equipment") { player -> }` |
| Item changed | `itemChange(EquipSlot.Weapon, "worn_equipment", Priority.HIGH) { player -> }` |
| [Combat Hit](combat-scripts#calculations) | `combatHit { player -> }`, `npcCombatHit { npc -> }`, `characterCombatHit { character -> }` |
| Special attack | `specialAttack("staff_of_light*") { player -> }` |
