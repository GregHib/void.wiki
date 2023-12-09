To help understand when the combat events are used and how they all work together and identify where introducing new content should be done.

## Cheatsheet

| Event | Use | Example |
|---|---|---|
| Hit.effectiveLevel() / Damage.effectiveLeve() | Override the "effective" level of the attacker or target in the accuracy rating calculation. | Turmoil/leech prayers, magic defence, stance, void set bonus |
| Hit.rating() | Modify the offensive or defensive rating of the attacker or target used in the accuracy calculation. | Special attack accuracy increases, Slayer helm task accuracy bonus |
| Hit.chance() | Modify the successful hit chance. | Seercull special is guaranteed to hit. |
| HitDamageModifier | Modify the maximum hit level. | High: Special attack damage increases<br>Medium: Protection prayers decrease<br>Low: Passive effects like berserker necklace or castle wars bracelet |


## Lifecycle
![flowchart of combat stages and events](https://i.imgur.com/PTe5v3w.png)