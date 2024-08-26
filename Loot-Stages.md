# 1.20.1
To work, you need to import a package `import mods.lootstages.LootStages;`

## addLootTable

A method that prevents the loot table from falling out while the player has no stage

```ts
LootStages.addLootTable(String stage, ResourceLocation table);

LootStages.addLootTable("one", <resource:minecraft:blocks/dirt>);
```

| Param | Type             | Description                       | Example                            |
|-------|------------------|-----------------------------------|------------------------------------|
| stage | String           | The stage that blocks the release | `"one"`                            |
| table | ResourceLocation | The ID of the loot table          | `<resource:minecraft:blocks/dirt>` |



```ts
LootStages.addLootTable(String stage, ResourceLocation[] table);

LootStages.addLootTable("one", [<resource:minecraft:blocks/dirt>, <resource:minecraft:chests/village/village_armorer>]);
```

| Param | Type               | Description                       | Example                                                                                   |
|-------|--------------------|-----------------------------------|-------------------------------------------------------------------------------------------|
| stage | String             | The stage that blocks the release | `"one"`                                                                                   |
| table | ResourceLocation[] | The ID of the loot table          | `[<resource:minecraft:blocks/dirt>, <resource:minecraft:chests/village/village_armorer>]` |

<br>

## addLootTableReplace

A method that allows you to replace the dropdown of the loot table while the player has no stage with another table

```ts
LootStages.addLootTableReplace(String stage, ResourceLocation table, ResourceLocation replaceTable);

LootStages.addLootTableReplace("one", <resource:minecraft:blocks/dirt>, <resource:minecraft:chests/village/village_armorer>);
```

| Param        | Type             | Description                                          | Example                                               |
|--------------|------------------|------------------------------------------------------|-------------------------------------------------------|
| stage        | String           | The stage that blocks the release                    | `"one"`                                               |
| table        | ResourceLocation | The ID of the loot table                             | `<resource:minecraft:blocks/dirt>`                    |
| replaceTable | ResourceLocation | Loot table to be replaced by the original loot table | `<resource:minecraft:chests/village/village_armorer>` |

```ts
LootStages.addLootTableReplace(String stage, ResourceLocation[] table, ResourceLocation replaceTable);

LootStages.addLootTableReplace("one", [<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>], <resource:minecraft:chests/village/village_armorer>);
```

| Param        | Type               | Description                                          | Example                                                                                                         |
|--------------|--------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| stage        | String             | The stage that blocks the release                    | `"one"`                                                                                                         |
| table        | ResourceLocation[] | The ID of the loot table                             | `[<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>]` |
| replaceTable | ResourceLocation   | Loot table to be replaced by the original loot table | `<resource:minecraft:chests/village/village_armorer>`                                                           |

## addLootTableReplaceRandom

A method that allows you to replace the dropdown of the loot table while the player has no stage with a random table

```ts
LootStages.addLootTableReplaceRandom(String stage, ResourceLocation table, ResourceLocation[] replaceTable);

LootStages.addLootTableReplaceRandom("one", <resource:minecraft:blocks/dirt>, [<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>]);
```
| Param        | Type               | Description                                          | Example                                                                                                         |
|--------------|--------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| stage        | String             | The stage that blocks the release                    | `"one"`                                                                                                         |
| table        | ResourceLocation   | The ID of the loot table                             | `<resource:minecraft:blocks/dirt>`                                                                              |
| replaceTable | ResourceLocation[] | Loot table to be replaced by the original loot table | `[<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>]` |


```ts
LootStages.addLootTableReplaceRandom(String stage, ResourceLocation[] table, ResourceLocation[] replaceTable);

LootStages.addLootTableReplaceRandom("one", [<resource:minecraft:blocks/dirt>, <resource:minecraft:blocks/iron_block>], [<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>]);
```
| Param        | Type               | Description                                          | Example                                                                                                         |
|--------------|--------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| stage        | String             | The stage that blocks the release                    | `"one"`                                                                                                         |
| table        | ResourceLocation[] | The ID of the loot table                             | `[<resource:minecraft:blocks/dirt>, <resource:minecraft:blocks/iron_block>]`                                    |
| replaceTable | ResourceLocation[] | Loot table to be replaced by the original loot table | `[<resource:minecraft:chests/village/village_fisher>, <resource:minecraft:chests/village/village_weaponsmith>]` |

## addLootTableItem

A methods that allows you to limit the drop of specific items from the loot table until the player has a stage

```ts
LootStages.addLootTableItem(String stage, ResourceLocation table, ItemStack items);
LootStages.addLootTableItem(String stage, ResourceLocation table, ItemStack[] items);
LootStages.addLootTableItem(String stage, ResourceLocation[] table, ItemStack items);
LootStages.addLootTableItem(String stage, ResourceLocation[] table, ItemStack[] items);
```

## addLootTableItem

A method that will allow you to replace items from the loot tab with other items while the player has no stage

```ts
LootStages.addLootTableItem((String stage, ResourceLocation table, ItemStack items, ItemStack replace);
LootStages.addLootTableItem((String stage, ResourceLocation table, ItemStack[] items, ItemStack replace);
LootStages.addLootTableItem(String stage, ResourceLocation[] table, ItemStack items, ItemStack replace);
LootStages.addLootTableItem(String stage, ResourceLocation[] table, ItemStack[] items, ItemStack replace);
```
