# LootRoll – Handoff to Claude Code

## Who you're working with
- New to coding; wants to learn as they go. Explain changes in plain language and keep steps small.
- Has said they'd like to eventually work in Kotlin. Don't convert anything without asking first; offer it once the Java version builds and runs.

## Project goal
Fabric mod for **Minecraft Java 26.2** (released 2026-06-16), **Fabric Loader 0.19.3**. Replaces the normal chest screen on **naturally generated chests** with a custom slot-machine screen.

Requirements the user confirmed:
1. Opening a natural chest shows a custom screen instead of the vanilla inventory.
2. An animated **row of items** rolls, with rarities Common / Uncommon / Rare / Epic / Legendary.
3. **Per-player** results on servers (each player gets different loot from the same chest).
4. **One roll per player per chest, permanently.** Persisted across restarts.
5. After the animation, the chest's loot is **revealed visually, then the player takes it normally** (this is NOT "item goes straight into inventory"; see Known Gaps).
6. Rarity weights editable in a config file, with sensible defaults.

## Current state
- ~18 files were generated in chat (Java, Gradle, JSON). **Never compiled or run.** Treat as a first draft.
- The user then pulled a **newer official Fabric example mod template** and hit this on `gradlew.bat`:
  `Dependency requires at least JVM runtime version 21. This build uses a Java 17 JVM.`
- Fix advised: install JDK 21 and set `org.gradle.java.home` in `~/.gradle/gradle.properties` (and JAVA_HOME). Not yet confirmed fixed.

## First steps for you
1. Inspect the actual project folder; the user's template is the source of truth for build config. **Use the template's `build.gradle`, `gradle.properties`, loom version and mappings; do not restore the draft's versions.** The draft's `gradle.properties` used placeholder 1.21.4 Yarn values only because 26.2 mappings weren't known. 26.x may use different mappings/loom setup than the draft assumed; check the template and docs.fabricmc.net.
2. Confirm `java -version` is 21+ and that `./gradlew build` gets past configuration.
3. Port or reconcile the draft sources into the template's package/layout (draft uses split source sets: `src/main` + `src/client`).
4. Fix compile errors caused by API/mapping differences (see Likely API drift).
5. Then address Known Gaps, then test in a dev client (`./gradlew runClient`) and a dedicated server (`runServer`) with 2 accounts if possible.

## Draft architecture (mod id `lootroll`, package `com.lootroll`)
| File | Role |
|---|---|
| `LootRollMod` | Main init: loads config, inits roll data, registers screen handler type + server networking |
| `config/LootRollConfig` | Gson, `config/lootroll.json`; fields `commonWeight`=60, `uncommonWeight`=25, `rareWeight`=10, `epicWeight`=4, `legendaryWeight`=1, `winnerCount`=1 |
| `data/Rarity` | Enum, colors, weighted `roll(Random)` using live config |
| `data/RollResult` | Record (ItemStack + Rarity) with packet codec |
| `data/LootRollGenerator` | Builds a 7-slot strip; winner index 3; seeded from `chestPos.asLong() ^ playerUUID`; **hardcoded item pools per rarity** |
| `data/ChestRollData` | Tracks `dimension:x,y,z -> set of player UUIDs` in `<world>/data/lootroll_rolls.dat` (NBT) |
| `network/LootRollNetwork` | S2C `OpenRollScreenPayload` (pos, dim, strip); C2S `ClaimLootPayload`; server re-validates and awards |
| `mixin/ChestBlockMixin` | Injects at HEAD of `ChestBlock.onUse` (server only); if chest has unresolved loot table and player hasn't rolled → send payload, cancel open |
| `screen/LootRollScreenHandler` | Minimal handler with `OpenData` record |
| `client/LootRollClient` | Registers screen; receives payload; opens `LootRollScreen` |
| `client/screen/LootRollScreen` | Animation (40 ticks full speed + 30 ticks quadratic ease-out), rarity-colored winner border, Claim button, Esc blocked until done |
| Resources | `fabric.mod.json`, `lootroll.mixins.json`, `lootroll.client.mixins.json` (empty), `lang/en_us.json` |

## Known gaps (bugs/design problems in the draft)
1. **Doesn't match requirement 5.** Draft gives the player only the single "winner" item into their inventory on Claim. After that, the vanilla chest opens with its original shared loot. Intended behavior: per-player generated contents shown in the roll, then the player takes them from a normal-looking inventory. Needs a real design (e.g. generate the chest's real loot table per player with a player-seeded `LootContextParameterSet`, show those items in the reel, then open a per-player inventory).
2. **Per-player loot isn't real.** Because the vanilla loot table resolves on first open by anyone, the `hasUnresolvedLootTable()` check fails for everyone afterward. Natural-chest detection should be reworked (e.g. detect loot-table presence before resolution, or intercept earlier) and not depend on that flag.
3. **Animation scrolls vertically, not horizontally.** `renderSlot` offsets Y by the sub-pixel scroll; it should be a horizontal reel (long strip, e.g. 30–50 items, ending exactly on the winner under a center marker).
4. Loot pools are hardcoded and unrelated to the chest's actual loot table. Consider drawing from the real loot table and assigning rarity by item/value, or making pools configurable.
5. Interaction takes two clicks (first opens roll screen, second opens chest).
6. Screen handler is registered as an `ExtendedScreenHandlerType` but the client opens the screen manually with a synthetic syncId. Either use a proper open flow or switch to a plain `Screen` since no slots are used.
7. Missing: `icon.png` referenced in `fabric.mod.json`, a LICENSE file referenced in `build.gradle`; `lootroll.client.mixins.json` has no mixins (remove it or drop the reference).
8. Trapped chests, barrels, shulker boxes, and minecart chests are not handled (only `ChestBlock`). Confirm scope with the user.

## Likely API drift to verify against 26.2
- `ChestBlock.onUse` signature/name (changed in recent versions; may now be `useWithoutItem` or similar).
- NBT read API (`NbtIo.read`, `NbtCompound.getList/getKeys`) now returns Optionals in newer versions.
- `ExtendedScreenHandlerType`, `HandledScreens.register`, `DrawContext` methods, `ButtonWidget.builder`.
- Fabric networking (`PayloadTypeRegistry`, `ServerPlayNetworking`, `ClientPlayNetworking`) and `CustomPayload` codecs.
- Any Yarn-vs-Mojang-names change in 26.x. Check docs.fabricmc.net/develop for the current naming.

## Lootr compatibility (decision pending)
Lootr (very popular, also per-player instanced loot) replaces natural containers with its own block/block-entity types, so `ChestBlockMixin` would never fire on them, and the loot-table-flag check would also break. Two mods overlap in purpose. Options: (a) document as incompatible, (b) add optional integration with a second mixin on Lootr's chest block, using `ChestRollData` as the source of truth. Ask the user before investing; default to (a) for now.

## Suggested order of work
1. Get a clean build + `runClient` launching with the mod loaded.
2. Get the open → animate → claim flow working end to end with the draft logic.
3. Fix gaps 1–3 (real per-player loot, reliable natural-chest detection, horizontal reel).
4. Test multiplayer (two players, same chest, different results; persistence after restart).
5. Optional: Lootr decision, more container types, Kotlin conversion.

## Update (2026-12-01): retargeted to Minecraft 26.3
- Project scaffolded from the latest official Fabric template in `lootroll/`; `./gradlew build` passes with an empty mod.
- Versions: Minecraft **26.3**, Fabric Loader **0.20.1**, Fabric API **0.167.0+26.3**, Loom **1.19-SNAPSHOT**, Gradle 9.8.2.
- **Requires JDK 25** (not 21). Set `org.gradle.java.home` / JAVA_HOME to a JDK 25 install.
- 26.x ships unobfuscated with **Mojang names** (no Yarn). Draft code written with Yarn names (`ChestBlock.onUse`, `NbtCompound`, `DrawContext`, `ButtonWidget`, …) must be ported to Mojang names (`useWithoutItem`, `CompoundTag`, `GuiGraphics`, `Button`, …).
- Draft sources are not yet in the repo; port them in once provided.
