# How to build cache from scratch

1. Download an original 634 cache from: [My archive](https://gregs.world/archive/rs2/cache/), [Displee's archive](https://www.displee.com/archive/rs2/634/) or [OpenRS2 Caches](https://archive.openrs2.org/caches)

2. Extract into `/data/cache/` directory

## Add shops

3. Download 718-742 cache

4. Run `InventoryConverter.kt` with modified paths

## Add item equip and other parameter data

5. Run `DefinitionsParameterConverter.kt` with modified paths

## Add missing maps

6. Download "727 with most xteas" cache, [681 cache](https://archive.openrs2.org/caches/runescape/280) and [537 cache](https://archive.openrs2.org/caches/runescape/257)

7. Run `MapPacker.kt` with modified paths

8. Optionally run `XteaValidator.kt` to verify the cache has 100% map coverage.