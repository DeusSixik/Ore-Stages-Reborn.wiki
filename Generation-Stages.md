To work, you need to import a package `import mods.generationstages.GenerationStages;`

## Commands
`/ct dump gen_stages_biome` - dump all bioms <br>
`/ct dump gen_stages_features` - dump all features <br>
`/ct dump gen_stages_structures` - dump all structures <br>

### addStructureStage

***A method that allows you to limit the appearance of structures in the world***

```ts
GenerationStages.addStructureStage(String stage, ResourceLocation structure);

GenerationStages.addStructureStage("one", <resource:minecraft:stronghold>);
```

| Param     | Type             | Description                                                         | Example                           |
|-----------|------------------|---------------------------------------------------------------------|-----------------------------------|
| stage     | String           | A stage that limits the emergence                                   | `"one"`                           |
| structure | ResourceLocation | ID of a structure that will not appear until the player has a stage | `<resource:minecraft:stronghold>` |

<br>

```ts
GenerationStages.addStructureStage(String stage, ResourceLocation[] structure);

GenerationStages.addStructureStage("one", [<resource:minecraft:stronghold>, <resource:minecraft:swamp_hut>]);
```

| Param     | Type               | Description                                                         | Example                                                             |
|-----------|--------------------|---------------------------------------------------------------------|---------------------------------------------------------------------|
| stage     | String             | A stage that limits the emergence                                   | `"one"`                                                             |
| structure | ResourceLocation[] | ID of a structure that will not appear until the player has a stage | `[<resource:minecraft:stronghold>, <resource:minecraft:swamp_hut>]` |

<br>

### addFeatureStages

***A method to limit the appearance of features in the world.***

**Features** - ***it's are objects in the world such as trees, grass, ore, etc.***

```ts
GenerationStages.addFeatureStages(String stage, ResourceLocation feature);

GenerationStages.addFeatureStages("one", <resource:minecraft:tree>);
```

| Param   | Type             | Description                                                    | Example                     |
|---------|------------------|----------------------------------------------------------------|-----------------------------|
| stage   | String           | A stage that limits the emergence                              | `"one"`                     |
| feature | ResourceLocation | ID features that will not appear unless the player has a stage | `<resource:minecraft:tree>` |

```ts
GenerationStages.addFeatureStages(String stage, ResourceLocation[] feature);

GenerationStages.addFeatureStages("one", [<resource:minecraft:tree>, <resource:minecraft:ore>]);
```

| Param   | Type               | Description                                                    | Example                                                 |
|---------|--------------------|----------------------------------------------------------------|---------------------------------------------------------|
| stage   | String             | A stage that limits the emergence                              | `"one"`                                                 |
| feature | ResourceLocation[] | ID features that will not appear unless the player has a stage | `[<resource:minecraft:tree>, <resource:minecraft:ore>]` |

### addBiomeStages

***A method that will limit the appearance of biomes until the player has a stage***

```ts
GenerationStages.addBiomeStages(String stage, ResourceLocation biome);

GenerationStages.addBiomeStages("one", <resource:minecraft:plains>);
```
| Param | Type             | Description                                                 | Example                       |
|-------|------------------|-------------------------------------------------------------|-------------------------------|
| stage | String           | A stage that limits the emergence                           | `"one"`                       |
| biome | ResourceLocation | ID biome that will not appear unless the player has a stage | `<resource:minecraft:plains>` |

```ts
GenerationStages.addBiomeStages(String stage, ResourceLocation biome);

GenerationStages.addBiomeStages("one", [<resource:minecraft:plains>, <resource:minecraft:snowy_taiga>]);
```
| Param | Type               | Description                                                 | Example                                                           |
|-------|--------------------|-------------------------------------------------------------|-------------------------------------------------------------------|
| stage | String             | A stage that limits the emergence                           | `"one"`                                                           |
| biome | ResourceLocation[] | ID biome that will not appear unless the player has a stage | `[<resource:minecraft:plains>, <resource:minecraft:snowy_taiga>]` |
