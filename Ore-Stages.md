To work, you need to import a package `import mods.orestages.OreStages;`
<br>


```ts
OreStages.addOreStage(String stage, BlockState block);

OreStages.addOreStage("one", <blockstate:minecraft:grass_block:snowy=false>);
```

| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:grass_block:snowy=false>` |
<br>

```ts
OreStages.addOreStage(String stage, BlockState block, BlockState replaceBlock)

OreStages.addOreStage("one", <blockstate:minecraft:deepslate_coal_ore>, <blockstate:minecraft:deepslate:axis=y>);
```

| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:deepslate_coal_ore>` |
| replaceBlock  | BlockState  | The block to be replaced with     | `<blockstate:minecraft:deepslate:axis=y>`   |
<br>

```ts
OreStages.addOreStage(String stage, BlockState block, boolean explosion)

OreStages.addOreStage("one", <blockstate:minecraft:deepslate_coal_ore>, true);
```

| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:deepslate_coal_ore>` |
| explosion | bool | Will the block be destroyed by explosions if the player does not have a stage     | `true`   |
<br>

```ts
OreStages.addOreStage(String stage, BlockState block, BlockState replaceBlock, boolean explosion)

OreStages.addOreStage("one", <blockstate:minecraft:deepslate_coal_ore>, <blockstate:minecraft:deepslate:axis=y>, true)
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:deepslate_coal_ore>` |
| replaceBlock  | BlockState  | The block to be replaced with     | `<blockstate:minecraft:deepslate:axis=y>`   |
| explosion | bool | Will the block be destroyed by explosions if the player does not have a stage     | `true`   |
<br>

```ts
OreStages.addOreStage(String stage, KnownTag<Block> tag, BlockState replaceBlock)

OreStages.addOreStage("one", <tag:blocks:forge:stone>, <blockstate:minecraft:deepslate:axis=y>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| tag           | KnownTag<Block> | ForgeTag need replace             | `<tag:blocks:forge:stone>` |
| replaceBlock  | BlockState  | The block to be replaced with     | `<blockstate:minecraft:deepslate:axis=y>`   |
<br>

```ts
OreStages.addOreStage(String stage, KnownTag<Block> tag, BlockState replaceBlock, boolean explosion)

OreStages.addOreStage("one", <tag:blocks:forge:stone>, <blockstate:minecraft:deepslate:axis=y>, true);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| tag           | KnownTag<Block> | ForgeTag need replace             | `<tag:blocks:forge:stone>` |
| replaceBlock  | BlockState  | The block to be replaced with     | `<blockstate:minecraft:deepslate:axis=y>`   |
| explosion | bool | Will the block be destroyed by explosions if the player does not have a stage     | `true`   |