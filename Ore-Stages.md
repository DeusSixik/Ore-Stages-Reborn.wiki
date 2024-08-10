To work, you need to import a package `import mods.orestages.OreStages;`



```ts
OreStages.addOreStage(String stage, BlockState block);

OreStages.addOreStage("one", <blockstate:minecraft:grass_block:snowy=false>);
```

| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:grass_block:snowy=false>` |

```ts
OreStages.addOreStage(String stage, BlockState block, BlockState replaceBlock)

OreStages.addOreStage("one", <blockstate:minecraft:deepslate_coal_ore>, <blockstate:minecraft:deepslate:axis=y>)
```

| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | The block that will be restricted | `<blockstate:minecraft:deepslate_coal_ore>` |
| replaceBlock  | BlockState  | The block to be replaced with     | `<blockstate:minecraft:deepslate:axis=y>`   |