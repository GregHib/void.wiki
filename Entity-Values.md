Every entity has a [Values](https://github.com/GregHib/void/blob/9e3d43ff4fc60d7b6a39c3d51ca88281de96f8ce/engine/src/main/kotlin/world/gregs/voidps/engine/entity/Entity.kt#L14) container for storing variables and information. For client side variables see [Variables](https://github.com/GregHib/void/blob/main/engine/src/main/kotlin/world/gregs/voidps/engine/client/variable/Variables.kt).

By default entity values are only stored temporarily and will be lost/reset when the entity dies or the game restarts.

Value names should use lower camel case. e.g. `"in_combat"` not `"inCombat"`

## Getting

All entities have [extension functions](https://kotlinlang.org/docs/extensions.html) to simplify accessing Values
```kotlin
// normal way
val burrowing = giantMole.values.get<Boolean>("burrow")
// simplified to:
val burrow: Boolean = giantMole["burrow"]
```
> Note that this is the unsafe version and will throw an exception is the value hasn't previously been set.

The following safe version will return `false` if the value is unset.
```kotlin
// normal
val burrowing = giantMole.values.getOrDefault("burrow", false)
// simplified
val burrow = giantMole["burrow", false]
```
This is the recommended way of accessing values.

## Setting
Setting a value is straight-forward, it's important to use descriptive names to make sure values don't conflict with other content.
```kotlin
// normal
giantMole.values.set("burrow", true)
// simplified
giantMole["burrow"] = true
```

### Player saving
For players an optional `persist` parameter can be passed to save the value in the player's json file when they next logout.

```kotlin
// normal
giantMole.values.set("burrow", persist = true, value = true)
// simplified
giantMole["burrow", true] = true
```