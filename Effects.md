# ❗ Deprecated - See [Clocks](clocks) and [Timers](timers)❗

[Effects](thttps://github.com/GregHib/void/blob/main/engine/src/main/kotlin/world/gregs/voidps/engine/event/Priority.kt) are a sub-system on top of [Variables](./philosophy#flexibility-with-maps) for easily modifying entity flags over time. A flag in this context is a unique string id. e.g. "frozen".

# Manual effects
Effects can be manually started and stopped and checked at any time

```kotlin
entity.start("sleeping")
val sleeping: Boolean = entity.hasEffect("sleeping") // true
entity.stop("sleeping")
```

# Timed effects
Effects started with a number of ticks will continue to have that effect until the number of game ticks has passed.
```kotlin
entity.start("sleeping", ticks = 4)
// 4 ticks later..
val sleeping: Boolean = entity.hasEffect("sleeping") // false
```
> As with Values by default all information will be lost on logout
> Providing `persist = true` parameter will store the effect and resume the count down when they return to the game

## Time keeping

The remaining and elapsed functions can be used to find out the ticks left before the effect runs out and how long since the effect was started respectively.

```kotlin
entity.start("crying", ticks = 5)
// 2 ticks
val remaining: Long = entity.remaining("crying") // 3
val elapsed: Long = entity.elapsed("crying") // 2
```

> Effects that are finished or weren't started with a timer will always return -1

# Subscribing to effect changes

The start and stop of effects emits an [event](./events) which can be subscribed to

```kotlin
on<EffectStart>({ effect == "sleeping" }) { entity: Entity ->
    println("Zzz")
}
on<EffectStop>({ effect == "sleeping" }) { entity: Entity ->
    entity.setAnimation("yawn")
}
```

> Effects started with the `quiet = true` parameter won't emit events
