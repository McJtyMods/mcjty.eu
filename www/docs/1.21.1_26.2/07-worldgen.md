# Tutorial 7 World generation, loot, and dimensions

This chapter adds Cobalt Ore, a small Echo Shrine that appears in the
Overworld, and a dimension called the Echo. Mine the ore with an iron pickaxe
or better and smelt the raw cobalt into ingots. Each shrine contains a chest
and a portal. Right-click the portal to visit a matching shrine on the
surface of the Echo. The shrines share X and Z, and each sits at its own
terrain height. Right-click again to return to the original portal.

The main walkthrough uses **Minecraft 1.21.1 and NeoForge** in
`TutorialSeries`. The [26.2 addendum](#minecraft-262-differences) covers the
companion project.

## Build and try the example

From `TutorialSeries`, run the same Gradle tasks as in the earlier chapters.
Use `gradlew.bat` on Windows.

```bash
./gradlew runData
./gradlew build
./gradlew runClient
```

Create a **new default world** with cheats and structures enabled. Existing
chunks carry the blocks and structures they generated with. A fresh world makes
it easier to verify the new ore and shrine placement.

1. In Creative mode, run `/locate structure tutorialmod:echo_shrine` in the
   Overworld. Fly to the coordinates it reports and look for the small
   deepslate platform with amethyst pillars and a glowing blue block.
   If the command finds no nearby shrine, explore farther and run it again.
2. Open the chest. It gives one to three Cobalt Ingots. Right-click the blue
   Echo Portal with an empty hand. You should arrive on the matching portal
   at ground level in the Echo, with the same X and Z. Walk to the edge of
   the shrine to see how its floor meets the terrain. Look down at the portal
   and right-click again to return to the original shrine. Open the Echo
   chest on a later visit to check that its contents persist. The Echo Wilds
   biome appears as `tutorialmod:echo_wilds` on the F3 screen.
3. Look for cobalt in stone around Y 8–56. For a quicker tool test,
   place several Cobalt Ore blocks from the **Tutorial Mod** tab on the
   surface and switch to Survival. A stone pickaxe yields no drop. An iron
   pickaxe drops Raw Cobalt. Smelt the raw item in a furnace or blast furnace.
   Silk Touch gives the ore block, and Fortune can increase the raw drop.
4. To sample the vanilla dungeon loot integration, run
   `/loot give @s loot minecraft:chests/simple_dungeon` a few times. Each
   roll keeps the dungeon rewards and has a 25% chance of adding cobalt.

## Where the files go

| Source | What it provides |
| --- | --- |
| `src/main/java` | Block and item registration, portal travel and saved links, and datagen providers |
| `src/main/resources/assets/tutorialmod/textures` | The ore, raw cobalt, ingot, and portal sprites |
| `src/main/resources/data/tutorialmod` | Authored worldgen JSON, chest loot, and the compressed shrine NBT |
| `src/main/resources/data/neoforge` | The 1.21.1 global loot modifier list |
| `src/generated/resources` | Models, names, mining and material tags, block drops, recipes, and recipe unlocks written by datagen |

The build includes both resource folders. Edit the Java providers for
generated JSON and edit the authored files directly under `src/main/resources`.
Nearly all of the world rules in this chapter are vanilla data. NeoForge adds
a biome modifier for the ore and a loot modifier for vanilla dungeon chests.

## Register and mine the ore

In `ModBlocks`, register `cobalt_ore` as a regular `Block`. Give it stone-like
hardness and require the right tool to get drops.

```java
public static final DeferredBlock<Block> COBALT_ORE = BLOCKS.registerBlock(
        "cobalt_ore", Block::new, BlockBehaviour.Properties.of()
                .mapColor(MapColor.STONE).strength(3.0F, 3.0F).requiresCorrectToolForDrops());
```

Register its block item with `registerSimpleBlockItem` in `ModItems`, then use
`registerSimpleItem` for `raw_cobalt` and `cobalt_ingot`. Add all three items
to `ModCreativeTabs`. In `ModBlockStateProvider`, use `simpleBlockWithItem`
with `cubeAll` for the ore and `basicItem` for each of the two flat items.
Put the corresponding PNGs under `textures/block` and `textures/item`, and
add their names to `ModLanguageProvider`.

### Mining tags and material tags

In `ModBlockTagsProvider`, add the ore to both vanilla block tags.

```java
var cobaltOre = ModBlocks.COBALT_ORE.get();
tag(BlockTags.MINEABLE_WITH_PICKAXE).add(cobaltOre);
tag(BlockTags.NEEDS_IRON_TOOL).add(cobaltOre);
```

The pickaxe tag selects the effective tool type. The iron-tool tag makes
lower-tier pickaxes incorrect, and `requiresCorrectToolForDrops()` makes
the block honor that restriction when dropping loot.

Use common `c:` tags so other mods and data packs can identify the materials.
The block and the item that places it live in separate registries, so there
are separate JSON files for the same tag ID.

| Entry | Common tags |
| --- | --- |
| Cobalt Ore block and block item | `c:ores/cobalt`, `c:ores`, `c:ores_in_ground/stone`, `c:ore_rates/singular` |
| Raw Cobalt item | `c:raw_materials/cobalt`, `c:raw_materials` |
| Cobalt Ingot item | `c:ingots/cobalt`, `c:ingots` |

Add the ore block to `c:ores/cobalt` and include that tag in `Tags.Blocks.ORES`
with `addTag`. Add it to the stone-hosted and singular-yield tags in the same
provider. The yield tag describes the base drop of one item. The loot table
handles the actual quantity.

In the 1.21.1 `ModItemTagsProvider`, use `copy` to generate the item
counterparts of the three leaf ore tags from the block provider. Add the
cobalt ore item tag to `Tags.Items.ORES`, and put the raw and ingot items in
their material tags. Link those two tags into the common
`Tags.Items.RAW_MATERIALS` and `Tags.Items.INGOTS` parents. Register the item
provider in `ModDataGenerators` with the block provider's `contentsGetter()`
so the item generator can read the block tags it copies.

### Drops and cooking

Add this line to `generate()` in `ModBlockLootTableProvider`.

```java
add(ModBlocks.COBALT_ORE.get(), createOreDrop(ModBlocks.COBALT_ORE.get(), ModItems.RAW_COBALT.get()));
```

`createOreDrop` generates the usual vanilla ore behavior. Silk Touch selects
the ore block. Otherwise the raw drop receives the ore Fortune bonus and
normal explosion decay.

In `ModRecipeProvider.buildRecipes`, use `SimpleCookingRecipeBuilder` with
Raw Cobalt as the ingredient and Cobalt Ingot as the result.

```java
Ingredient rawCobalt = Ingredient.of(ModItems.RAW_COBALT.get());
SimpleCookingRecipeBuilder.smelting(rawCobalt, RecipeCategory.MISC,
                ModItems.COBALT_INGOT.get(), 0.7F, 200)
        .unlockedBy("has_raw_cobalt", has(ModItems.RAW_COBALT.get()))
        .save(recipeOutput, TutorialMod.MOD_ID + ":cobalt_ingot_from_smelting");
SimpleCookingRecipeBuilder.blasting(rawCobalt, RecipeCategory.MISC,
                ModItems.COBALT_INGOT.get(), 0.7F, 100)
        .unlockedBy("has_raw_cobalt", has(ModItems.RAW_COBALT.get()))
        .save(recipeOutput, TutorialMod.MOD_ID + ":cobalt_ingot_from_blasting");
```

Both recipes give 0.7 experience per ingot. The times are in ticks, so the blast
furnace takes five seconds and the regular furnace takes ten at 20 ticks per
second. The explicit IDs keep both recipes in the mod namespace. The
`has_raw_cobalt` criterion unlocks them in the recipe book.

## Generate cobalt underground

The three files below each answer a different question. All paths in this
section start at `src/main/resources/data/tutorialmod/`.

### What does a vein look like?

`worldgen/configured_feature/cobalt_ore.json` uses Minecraft's existing ore
feature. The target rule matches blocks in `minecraft:stone_ore_replaceables`
and replaces them with our ore. Our single ore block has a stone texture, so
this example only adds a stone-hosted variant.

```json
{
  "type": "minecraft:ore",
  "config": {
    "size": 7,
    "discard_chance_on_air_exposure": 0.0,
    "targets": [
      {
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:stone_ore_replaceables"
        },
        "state": { "Name": "tutorialmod:cobalt_ore" }
      }
    ]
  }
}
```

`size` controls the vein geometry. The actual number of blocks depends on
how many positions in the vein match the replacement rule.

### Where and how often does it try?

`worldgen/placed_feature/cobalt_ore.json` references the configured feature.
The count modifier starts six attempts per chunk. `in_square` spreads them
across the chunk's X and Z axes, and `height_range` chooses a starting Y from
8 to 56 inclusive. The final `biome` modifier checks that this placed feature
belongs in the biome at the attempted position.

```json
{
  "feature": "tutorialmod:cobalt_ore",
  "placement": [
    { "type": "minecraft:count", "count": 6 },
    { "type": "minecraft:in_square" },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:uniform",
        "min_inclusive": { "absolute": 8 },
        "max_inclusive": { "absolute": 56 }
      }
    },
    { "type": "minecraft:biome" }
  ]
}
```

### Which biomes get the placed feature?

`neoforge/biome_modifier/add_cobalt_ore.json` attaches the placed feature to
biomes in the common Overworld biome tag during the ore generation step. The
`#` means a tag reference. The Echo Wilds biome has its own ID and sits
outside that tag. [NeoForge biome modifiers](https://docs.neoforged.net/docs/1.21.1/worldgen/biomemodifier/)

```json
{
  "type": "neoforge:add_features",
  "biomes": "#c:is_overworld",
  "features": "tutorialmod:cobalt_ore",
  "step": "underground_ores"
}
```

## Build and export the shrine with a structure block

The template is a 5 × 4 × 5 volume in X, Y, Z order. The portal uses a regular
block model and emits light. Register it in `ModBlocks` with
`EchoPortalBlock::new`, add its cube model in `ModBlockStateProvider`, and add
its name and messages in `ModLanguageProvider`. It is a fixture of the
shrine, with no block item or break drop. Use `noLootTable()` on its block
properties and place it with a command while building the template.

Use a separate Creative world with cheats enabled. This walkthrough uses
`0 100 0` for the northwest corner of the floor. Fly there first and choose a
clear spot. The relative positions also work if you build somewhere else and
adjust the commands by the same offset.

1. Make a 5 × 5 polished deepslate floor at Y 100. At each of the four
   corners, stack chiseled deepslate, amethyst, and polished deepslate up to
   Y 103. Leave the space above the center open for arriving players.
2. Put the portal one block above the middle of the floor at
   `2 101 2`. Put the chest immediately north of it at `2 101 1`.
   Give the chest its loot table with the command below and leave the chest
   unopened. Opening it before saving would roll its contents into the
   template. You can inspect the chest's `LootTable` with `/data get block`.

   ```mcfunction
   /fill 0 100 0 4 100 4 minecraft:polished_deepslate
   /setblock 2 101 2 tutorialmod:echo_portal[facing=north]
   /setblock 2 101 1 minecraft:chest[facing=east]{LootTable:"tutorialmod:chests/echo_shrine"}
   /data get block 2 101 1 LootTable
   ```

3. Run `/give @s minecraft:structure_block` and place it at
   `-1 100 0`, just outside the floor. Open it and select **Save** mode.
   Set **Structure Name** to `tutorialmod:echo_shrine`, **Relative Position**
   to `1 0 0`, and **Structure Size** to `5 4 5`. Disable **Include
   Entities**. Check the bounding box encloses the floor, the tops of the
   pillars, and the air around the portal. Click **Save** in the screen to
   write the file.
4. Copy the file from the authoring world into the mod resources and restart
   the dev client so it picks up the bundled resource.

   ```text
   run/saves/<world>/generated/tutorialmod/structures/echo_shrine.nbt
   → src/main/resources/data/tutorialmod/structure/echo_shrine.nbt
   ```

   The world save's `structures` directory is plural in 1.21.1. The mod's
   data pack directory is singular. Use the GUI Save button for the disk
   export. A redstone pulse in Save mode only updates the in-memory template.

To preview the exported NBT, stand in a clear area and run
`/place template tutorialmod:echo_shrine ~ ~ ~`. Repeat in a different
world to verify that the mod can load the bundled template. A world-local
export with the same ID takes precedence in the authoring world.
[Minecraft Wiki structure block controls](https://minecraft.wiki/w/Structure_Block)

## Place the shrine in the Overworld

### How the four files work together

Follow the references from the worldgen placement rule down to the blocks
you saved with the structure block. All four paths are relative to
`data/tutorialmod/`.

| Resource | Question it answers | How it connects to the shrine |
| --- | --- | --- |
| Structure set · `worldgen/structure_set/echo_shrines.json` | Which chunks get a chance to generate a shrine? | `placement` picks candidate chunks. `structures` lists the complete structures available at those candidates. |
| Structure definition · `worldgen/structure/echo_shrine.json` | What should generate at a candidate, and where does it sit? | `biomes` limits the shrine to Plains, the heightmap sets its elevation, and `start_pool` selects the pool for the first piece. |
| Template pool · `worldgen/template_pool/echo_shrine.json` | Which piece can the jigsaw generator start with? | `elements` lists the choices. Our only element's `location` points to the shrine template. |
| Template · `structure/echo_shrine.nbt` | Which blocks go into that piece? | The saved 5 × 4 × 5 volume contains the floor, pillars, portal state, and chest's loot-table reference. |

```text
Structure set
  └─ structures[].structure → Structure definition
       └─ start_pool → Template pool
            └─ elements[].element.location → NBT template
```

In this example, the structure definition, template pool, and NBT template
all use the ID `tutorialmod:echo_shrine`. Minecraft resolves each reference
according to the field that contains it. For example, `start_pool` looks up
a template pool, and the pool element's `location` looks up a saved template.

### The template pool chooses a piece

A **template** is the saved arrangement of blocks. A **piece** is one use of
that template in a generated structure, at a particular position and
rotation. A larger jigsaw structure could use one piece for an entrance and
attach hallway pieces through jigsaw connector blocks. A pool can offer
several entrance or hallway templates, with weights controlling how likely
each is to be picked.

Our entire shrine fits in one template, so the pool offers one
`minecraft:single_pool_element` with weight 1. The generator always picks
that piece. Rigid projection keeps the floor and pillars together.

```json
{
  "fallback": "minecraft:empty",
  "elements": [
    {
      "weight": 1,
      "element": {
        "element_type": "minecraft:single_pool_element",
        "location": "tutorialmod:echo_shrine",
        "processors": "minecraft:empty",
        "projection": "rigid"
      }
    }
  ]
}
```

### The structure definition positions the piece

The `minecraft:jigsaw` structure uses the pool above as its `start_pool`.
It chooses one of four rotations for the start piece. The
`WORLD_SURFACE_WG` heightmap puts the piece at the surface and `beard_thin`
blends the surrounding terrain into the base. The `biomes` field limits
natural placement to Plains.

Use `size: 1` so the jigsaw placer emits the start piece. In a larger
structure, `size` limits how many levels of pieces can attach outward
from the start. The shrine template contains zero jigsaw connectors,
so generation ends with the start piece.

```json
{
  "type": "minecraft:jigsaw",
  "biomes": "minecraft:plains",
  "step": "surface_structures",
  "spawn_overrides": {},
  "terrain_adaptation": "beard_thin",
  "start_pool": "tutorialmod:echo_shrine",
  "size": 1,
  "start_height": {
    "absolute": 0
  },
  "project_start_to_heightmap": "WORLD_SURFACE_WG",
  "max_distance_from_center": 16,
  "use_expansion_hack": false
}
```

### The structure set picks candidate chunks

The set makes the shrine eligible for ordinary chunk generation. Its
`structures` list names the structure definition above. If the set offered
several structures, the weights here would apply to complete structures.
The weights in the template pool apply to pieces inside a structure.

```json
{
  "structures": [
    { "structure": "tutorialmod:echo_shrine", "weight": 1 }
  ],
  "placement": {
    "type": "minecraft:random_spread",
    "spacing": 20,
    "separation": 8,
    "salt": 5170269
  }
}
```

Spacing and separation are in chunks. With `random_spread`, Minecraft uses
the world seed and salt to choose one candidate chunk in each 20 × 20 chunk
region. The separation leaves room between neighboring regions' candidate
areas. A candidate in Plains can generate the shrine. If the biome check
fails, that region can go without one.

Use `/locate structure tutorialmod:echo_shrine` to find where worldgen puts
the shrine. In a clear area, `/place structure tutorialmod:echo_shrine`
runs the jigsaw definition at the chosen chunk for a preview, and
`/place template tutorialmod:echo_shrine` pastes the saved blocks directly.
The Echo portal also uses the NBT template directly when it creates the
matching shrine on first use.
[Minecraft Wiki structure sets](https://minecraft.wiki/w/Structure_set)

## Give the chests cobalt loot

The shrine chest's `LootTable` points to
`data/tutorialmod/loot_table/chests/echo_shrine.json`. This is a chest loot
table with one pool and one roll. Its only entry is `tutorialmod:cobalt_ingot`,
with a `minecraft:set_count` function that chooses between one and three.

```json
{
  "type": "minecraft:chest",
  "random_sequence": "tutorialmod:chests/echo_shrine",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "tutorialmod:cobalt_ingot",
          "functions": [
            {
              "function": "minecraft:set_count",
              "count": { "type": "minecraft:uniform", "min": 1, "max": 3 }
            }
          ]
        }
      ]
    }
  ]
}
```

A generated chest stores the table ID. Minecraft rolls it when the chest is
first accessed, then saves the resulting inventory. Since the Echo copy is
also placed from the template, it starts with its own unopened chest.

To give **vanilla monster-room chests** a chance of cobalt as well, add
`chests/cobalt_bonus.json`. Its pool is the same ingot entry with one extra
condition on the pool, `{"condition":"minecraft:random_chance","chance":0.25}`.
Use the following modifier at
`data/tutorialmod/loot_modifiers/dungeon_cobalt.json`.

```json
{
  "type": "neoforge:add_table",
  "conditions": [
    {
      "condition": "neoforge:loot_table_id",
      "loot_table_id": "minecraft:chests/simple_dungeon"
    }
  ],
  "table": "tutorialmod:chests/cobalt_bonus"
}
```

`neoforge:add_table` appends the bonus after the original dungeon loot is
rolled. The ID condition limits it to the monster-room chest table. On 1.21.1,
enable the modifier in `data/neoforge/loot_modifiers/global_loot_modifiers.json`.

```json
{
  "replace": false,
  "entries": ["tutorialmod:dungeon_cobalt"]
}
```

`replace: false` lets other packs contribute modifiers to the same list.
The two chest tables and the modifier use built-in codecs, so they need
only JSON. [NeoForge global loot modifiers](https://docs.neoforged.net/docs/1.21.1/resources/server/loottables/glm/)

## Give the portal a destination

### Define the Echo and its biome

`data/tutorialmod/dimension/echo.json` creates the dimension using the
vanilla `minecraft:overworld` dimension type. That supplies skylight, the
vertical build range, and a horizontal coordinate scale of 1. The noise
generator reuses the vanilla Overworld terrain settings so the Echo has
hills, valleys, and bodies of water. A fixed biome source uses our biome
at every position. [Minecraft Wiki dimension definitions](https://minecraft.wiki/w/Dimension_definition)

```json
{
  "type": "minecraft:overworld",
  "generator": {
    "type": "minecraft:noise",
    "biome_source": {
      "type": "minecraft:fixed",
      "biome": "tutorialmod:echo_wilds"
    },
    "settings": "minecraft:overworld"
  }
}
```

The biome file at `worldgen/biome/echo_wilds.json` gives the Echo Wilds
lavender sky and fog, muted blue grass, and its own water colors. It uses
vanilla cave carvers and places amethyst geodes in the third feature list,
the `local_modifications` step. The earlier two lists are empty so the
geode stays in the correct step. Precipitation and biome mob spawns are
disabled. The language file supplies the display name **Echo Wilds**.

### Place the matching shrine on first use

`EchoPortalBlock` starts with a north-facing block state in the template.
The template calls the block's `rotate` method during placement, so in a
naturally generated shrine the facing tells us which rotation was used.

In `useWithoutItem`, act on the server for a `ServerPlayer`. Choose the
target level from the source dimension. The Overworld goes to
`tutorialmod:echo` and the Echo goes to the Overworld. Look up the exact
destination in `EchoShrineLinks` before attempting placement. Only the
Overworld side can create a shrine.

In `placeSurfaceShrine`, get the template from the structure manager. The
portal is at local position `(2, 1, 2)`. Rotate around that anchor so the
template keeps the same 5 × 5 footprint and the portal keeps the desired
X and Z. The chest and pillars rotate with it.

```java
Rotation rotation = switch (facing) {
    case EAST -> Rotation.CLOCKWISE_90;
    case SOUTH -> Rotation.CLOCKWISE_180;
    case WEST -> Rotation.COUNTERCLOCKWISE_90;
    default -> Rotation.NONE;
};
var settings = new StructurePlaceSettings().setRotation(rotation)
        .setRotationPivot(PORTAL_OFFSET).setIgnoreEntities(true);
BlockPos origin = sourcePortal.subtract(PORTAL_OFFSET);
```

Load the destination chunks and sample the live `WORLD_SURFACE` heightmap
at each column of the rotated footprint. It gives the first position above
the surface, including water. Set the floor to the highest of those Y
values so the template can sit above slopes. For lower columns,
`OCEAN_FLOOR` finds the solid ground underneath any water. Fill the space
between that ground and the shrine floor with polished deepslate. This
produces a level platform with a foundation that meets the terrain on
every side.

Validate the template space and foundation before placing either. The
template goes into clear space, and the foundation fills only air or water.
The portal's final position is `origin.offset(PORTAL_OFFSET)` after setting
the origin's Y to the floor height.

### Remember both portal positions

Use the same Overworld `SavedData` storage pattern as the receiver directory
from Tutorial 6. `EchoShrineLinks` saves one entry containing the two block
positions for each pair and builds a lookup for each direction when loaded.
The first successful placement records the link and calls `setDirty()`.
Repeat visits use the saved destination, even when the terrain or chest
has changed. The return portal can recover the original Overworld Y after
a restart because the save stores the full source position.

The player arrives one block above the saved destination, on top of the
portal block. Check the arrival box against collisions, liquid, and world
border limits. As in Tutorial 6, use
`changeDimension(new DimensionTransition(...))` with zero velocity and
`DimensionTransition.PLACE_PORTAL_TICKET`. Preserve the player's view and
reset fall distance after a successful trip.

## Minecraft 26.2 differences

The companion project, `TutorialSeries26`, runs this episode on **Minecraft
26.2, NeoForge 26.2.0.75, and Java 25**. Copy over the textures, configured
and placed features, biome modifier, jigsaw definitions, dimension generator,
and chest loot tables. The table compares the APIs and file formats used in
the two projects.

| Area | 1.21.1 tutorial | 26.2 companion |
| --- | --- | --- |
| Block registration and IDs | Prebuilt `BlockBehaviour.Properties`, `ResourceLocation` | Properties callback to `registerBlock`, `Identifier` |
| Block and item tags | Add block and item values, copy matching ore tags from the block provider | Add `ResourceKey` values directly to each provider |
| Model generation | NeoForge `BlockStateProvider` and item models under `models/item/` | Minecraft `ModelProvider` and item definitions under `items/` |
| Cooking recipes | `RecipeProvider.buildRecipes(RecipeOutput)` | `RecipeProvider.Runner`, with builders that take `CookingBookCategory.MISC` |
| Portal state and feedback | `DirectionProperty` and `displayClientMessage(..., true)` | `EnumProperty<Direction>` and `sendOverlayMessage` |
| Surface height and travel | `getMinBuildHeight()` and `changeDimension(new DimensionTransition(...))` | `getMinY()` and `teleport(new TeleportTransition(...))` |
| Saved shrine links | `SavedData.Factory` and manual NBT loading and saving | `SavedDataType` and a codec with two `BlockPos.CODEC` fields per pair |
| Biome carvers and colors | `carvers.air` and integer colors under `effects` | A flat `carvers` array and hex colors split across `attributes` and `effects` |
| Dungeon loot modifier | Register the modifier ID in `data/neoforge/loot_modifiers/global_loot_modifiers.json` | NeoForge discovers the individual modifier file automatically |
| Structure block export | `generated/tutorialmod/structures/`, NBT `DataVersion` 3955 | `generated/tutorialmod/structure/`, NBT `DataVersion` 4903 |
| Data runs | `runData` | `runClientData` and `runServerData` |

### Cobalt registration and data generation

Pass a properties callback to `BLOCKS.registerBlock` so the registry can
supply the block ID before construction. In `ModItemTagsProvider`, extend
NeoForge's `net.neoforged.neoforge.common.data.ItemTagsProvider` and add the
ore, raw material, and ingot using their `getKey()` values. Register the
item tags in the server data listener.

In `ModBlockStateProvider`, call `blockModels.createTrivialCube` for the ore
and portal and `itemModels.generateFlatItem(..., ModelTemplates.FLAT_ITEM)`
for Raw Cobalt and the ingot. Add the cooking recipes to the existing runner's
`Provider.buildRecipes()`. Pass `CookingBookCategory.MISC` after
`RecipeCategory.MISC` and save through `output` with the same explicit recipe IDs.

### Portal travel and saved shrine links

The port uses the same transition API as the Tutorial 6 multiblocks. Pass
`TeleportTransition.PLACE_PORTAL_TICKET` to keep the destination chunk
available during arrival. Use `getMinY()` as the starting height when sampling
the surface, and keep the rotated footprint, foundation, and arrival checks
from the walkthrough.

In `EchoShrineLinks`, use a `RecordCodecBuilder` to encode the Overworld
and Echo positions with `BlockPos.CODEC`. The list codec rebuilds both
lookups when the data loads. Retrieve the links through
`computeIfAbsent(TYPE)` on the Overworld's data storage.

### Biome data, chest loot, and the shrine template

In `echo_wilds.json`, put the carver IDs directly in the `carvers` array.
Use `minecraft:visual/sky_color`, `minecraft:visual/fog_color`, and
`minecraft:visual/water_fog_color` in the biome's `attributes` map. Water
and grass color go in `effects`. Use hexadecimal strings for all five colors.

Keep the dungeon modifier at
`data/tutorialmod/loot_modifiers/dungeon_cobalt.json`. NeoForge 26.2.0.75
discovers that file directly and the port omits the old global list.

Export the template in 26.2 to get the current `DataVersion`. Keep the
5 × 4 × 5 footprint, the north-facing portal anchor, and the chest's
`LootTable`. Copy the binary from
`run/saves/<world>/generated/tutorialmod/structure/echo_shrine.nbt` to
`src/main/resources/data/tutorialmod/structure/echo_shrine.nbt`.

### Run the port

From the **26.2 companion project**, run the separate data generators, then
build and try the same walkthrough in a new world.

```bash
./gradlew runClientData runServerData
./gradlew build
./gradlew runClient
```
