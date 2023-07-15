## Characters

```kotlin
npc<Furious>(npcId = "wally", text = "Die, foul demon!", clickToContinue = false)
```

## Choices

Multi-choice options

```kotlin
choice {
    option("Yes I'm sure!") {
        npc<Cheerful>("There you go. It's a pleasure doing business with you!")
    }
    option("On second thoughts, no thanks.")
}
```

![image](https://github.com/GregHib/void/assets/5911414/424c7cd3-26ce-4eef-9e66-bd3984b06c3b)

Choices can be given custom titles
```kotlin
choice("Start the Cook's Assistant quest?") {
    option("Yes.") {
    }
    option("No.") {
    }
}
```

### Options

Anthing in an action will be executed after an option has been selected.
This can include a mix of delays and character modifications as well as other dialogues.
```kotlin
option("Yes I'm sure!") {
   player.inventory.remove("coins", cost)
   npc<Cheerful>("There you go. It's a pleasure doing business with you!")
}
```

Dialogues will end if an option without an action specified is selected
```kotlin
option("On second thoughts, no thanks.")
```

Options can be given an expression to have the player repeat the dialogue selected
```kotlin
// ❌ Manual
option("I'd like to trade.") {
    player<Unsure>("I'd like to trade.")
}
// ✅ Automatic
option<Unsure>("I'd like to trade.") {
}
```

Options be filtered so they are only displayed when the condition is met.
```kotlin
option("Can you teleport me to the Rune Essence?", { player["rune_mysteries"] == "completed" }) {
    player.tele(2910, 4830)
}
```

When only one options condition is met then that option will be automatically selected
```kotlin
choice {
    option<Talk>("Nothing, thanks.")
}
```
