[Kotlin Scripts](https://kotlinlang.org/docs/custom-script-deps-tutorial.html), `.kts` files, are the starting point for quickly and easily writing content in Void. They remove the hassle of creating classes, functions and connecting them up with the rest of the game server code.

All scripts belong in the `game` module under `world.gregs.voidps.world` (unless otherwise specified in `game.properties`)

![image](https://github.com/user-attachments/assets/bef39a5f-4e96-4c45-ba0a-23f7bf0a2a69)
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

## Script debugging

Normally you should have no problems adding and removing scripts but sometimes you might see the message on startup:

> DEBUG [ContentLoader] No auto-generated script file found, falling back to manual search.

This is not an issue however it will make startup slightly bit slower, it can be fixed by switching to the gradle builder or by adding a pre-build task to your build config:

### Switch to gradle build and run

`File | Settings | Build, Execution, Deployment | Build Tools | Gradle`
And change your `build and run` executor from IntelliJ to Gradle.

![image](https://github.com/user-attachments/assets/e07fe595-3057-4611-ab78-55723f1e96e2)

This will automatically compile a list of scripts (found in game/src/main/resources/scripts.txt) each time you rebuild/run the game.

### Adding build config pre-build task

Edit your Main build configuration

![image](https://github.com/user-attachments/assets/d02a841c-0ad5-49c9-84f9-092efadbbaa0)

Under `Before launch` add a `Run Gradle task`

![image](https://github.com/user-attachments/assets/f6e4c3a5-4c33-4e0d-b02c-2844f8c42220)

Select the `:game` project and fill out the `Tasks` field with the name "collectSourcePaths"
 
![image](https://github.com/user-attachments/assets/6d804f50-7cfa-483b-87fa-ef10fc4d81aa)

Click okay and drag the task before the `Build`:

![image](https://github.com/user-attachments/assets/ffbcc7f6-0d34-4c4e-8987-38227d912b5a)

Apply and enter.

### Broken script

If the server crashes on startup with an error similar to this message:
```kotlin
ERROR [ContentLoader] Failed to load script: content.script.name.Broken
java.lang.ClassNotFoundException: content.script.name.Broken
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:641)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:188)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:526)
	at java.base/java.lang.Class.forName0(Native Method)
	at java.base/java.lang.Class.forName(Class.java:421)
	at java.base/java.lang.Class.forName(Class.java:412)
	at ContentLoader.loadScript(ContentLoader.kt:47)
	at ContentLoader.load(ContentLoader.kt:28)
	at Main.preload(Main.kt:86)
	at Main.main(Main.kt:46)
ERROR [ContentLoader] Make sure the scripts package is correct.
```

It most likely means the script mentioned is missing a `package content.ScriptName` as mentioned in [Create a script](#creating-a-script).

If however this isn't the case then it's possible your scripts.txt file got out of sync. You can fix this by running
```gradle
gradle collectSourcePaths
```

```bash
./gradlew collectSourcePaths
```

Or manually deleting the scripts.txt file in `game/src/main/resources/`, `/game/out/production/resources/` or `/game/build/resources/main/`