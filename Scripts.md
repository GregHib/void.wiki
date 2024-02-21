[Kotlin Scripts](https://kotlinlang.org/docs/custom-script-deps-tutorial.html), `.kts` files, are the starting point for quickly and easily writing content in Void. They remove the hassle of creating classes and functions, and connecting them up with the rest of the game server code.

All scripts belong in the `game` module under `world.gregs.voidps.world` (unless otherwise specified in `game.properties`)

![Screenshot 2024-02-21 202918](https://github.com/GregHib/void/assets/5911414/9a8ad1b6-8b7c-436a-b642-fc00c2f7f1ef)
![Screenshot 2024-02-21 203331](https://github.com/GregHib/void/assets/5911414/95d87916-fb6c-4a59-a01e-6c369928341d)

## Creating a script

In IntelliJ right click the directory where you'd like to place to create a kotlin file (Shortcut: Alt + Insert)

![Screenshot 2024-02-21 204031](https://github.com/GregHib/void/assets/5911414/a15c451c-0071-4c22-b650-aa886f6ceb45)

Select `Kotlin script` from the list of options and enter a unique name for your script; it should start with an upper case and follow [CamelCaseConventions](https://en.wikipedia.org/wiki/Camel_case). 

![Screenshot 2024-02-21 204100](https://github.com/GregHib/void/assets/5911414/9fdf2df9-b118-4a4d-9774-384ee619cc11)

Now your script is created you should add the package name to the top if it isn't there already, you might also get a prompt to add it automatically.

![Screenshot 2024-02-21 204136](https://github.com/GregHib/void/assets/5911414/2caf49f4-4ae0-4042-9577-441d6a2674cd)

Now your script is ready and will automatically be picked up by the game engine the next time you run the game server.

## Script functions

There are a number of "helper functions" when writing scripts to make the process smoother, you can find examples of these all over the [docs](home) although a number of the basic one's can be found in [Entities](entities) and [Interactions](interactions).

For example if you want to send a message when a player logs in you can use `playerSpawn`:

```kotlin
playerSpawn { player ->
    player.message("Welcome to Void.", ChatType.Welcome)
}
```

or adding a boost when consuming an item use `consume`:

```kotlin
consume("cup_of_tea") { player: Player ->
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