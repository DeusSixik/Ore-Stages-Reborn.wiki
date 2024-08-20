To work, you need to import a package `import mods.playerstages.PlayerStages;`
<br>

```ts
PlayerStages.addArmor(String stage, ItemStack item);

PlayerStages.addArmor("one", <item:minecraft:iron_chestplate>);
```
| Param | type      | Description                     | Example                            |
|-------|-----------|---------------------------------|------------------------------------|
| stage | String    | Stage                           | `"one"`                            |
| item  | ItemStack | An item that will be restricted | `<item:minecraft:iron_chestplate>` |
<br>

```ts
PlayerStages.addArmor(String stage, KnownTag<ItemStack> item);

PlayerStages.addArmor("one", <tag:blocks:minecraft:dirt>);
```
| Param | type                | Description                         | Example                       |
|-------|---------------------|-------------------------------------|-------------------------------|
| stage | String              | Stage                               | `"one"`                       |
| item  | KnownTag<ItemStack> | An item tag that will be restricted | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addArmor(String stage, ItemStack[] items);

PlayerStages.addArmor("one", [<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]);
```
| Param | type        | Description                     | Example                                                                |
|-------|-------------|---------------------------------|------------------------------------------------------------------------|
| stage | String      | Stage                           | `"one"`                                                                |
| items | ItemStack[] | An item that will be restricted | `[<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]` |
<br>

```ts
PlayerStages.addItemUse(String stage, ItemStack item);

PlayerStages.addItemUse("one", <item:minecraft:iron_chestplate>);
```
| Param | type      | Description                     | Example                            |
|-------|-----------|---------------------------------|------------------------------------|
| stage | String    | Stage                           | `"one"`                            |
| item  | ItemStack | An item that will be restricted | `<item:minecraft:iron_chestplate>` |
<br>

```ts
PlayerStages.addItemUse(String stage, KnownTag<ItemStack> item);

PlayerStages.addItemUse("one", <tag:blocks:minecraft:dirt>);
```
| Param | type                | Description                         | Example                       |
|-------|---------------------|-------------------------------------|-------------------------------|
| stage | String              | Stage                               | `"one"`                       |
| item  | KnownTag<ItemStack> | An item tag that will be restricted | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addItemUse(String stage, ItemStack[] items);

PlayerStages.addItemUse("one", [<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]);
```
| Param | type        | Description                     | Example                                                                |
|-------|-------------|---------------------------------|------------------------------------------------------------------------|
| stage | String      | Stage                           | `"one"`                                                                |
| items | ItemStack[] | An item that will be restricted | `[<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]` |
<br>


```ts
PlayerStages.addBlockPlace(String stage, Block block);

PlayerStages.addBlockPlace("one", <block:minecraft:grass_block>);
```
| Param | type   | Description                                                  | Example                         |
|-------|--------|--------------------------------------------------------------|---------------------------------|
| stage | String | Stage                                                        | `"one"`                         |
| block | Block  | A block that will be limited in the possibility of placement | `<block:minecraft:grass_block>` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, KnownTag<Block> block);

PlayerStages.addBlockPlace("one", <block:minecraft:grass_block>);
```
| Param | type            | Description                                                  | Example                       |
|-------|-----------------|--------------------------------------------------------------|-------------------------------|
| stage | String          | Stage                                                        | `"one"`                       |
| block | KnownTag<Block> | A block that will be limited in the possibility of placement | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, Block[] block);

PlayerStages.addBlockPlace("one", [<block:minecraft:grass_block>, <block:minecraft:deepslate>]);
```
| Param | type    | Description                                                  | Example                                                        |
|-------|---------|--------------------------------------------------------------|----------------------------------------------------------------|
| stage | String  | Stage                                                        | `"one"`                                                        |
| block | Block[] | A block that will be limited in the possibility of placement | `[<block:minecraft:grass_block>, <block:minecraft:deepslate>]` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, BlockState block);

PlayerStages.addBlockPlace("one", <blockstate:minecraft:deepslate:axis=y>);
```
| Param | type       | Description                                                  | Example                                   |
|-------|------------|--------------------------------------------------------------|-------------------------------------------|
| stage | String     | Stage                                                        | `"one"`                                   |
| block | BlockState | A block that will be limited in the possibility of placement | `<blockstate:minecraft:deepslate:axis=y>` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, BlockState[] block);

PlayerStages.addBlockPlace("one", [<blockstate:minecraft:deepslate:axis=y>, <blockstate:minecraft:grass_block:snowy=false>]);
```
| Param | type         | Description                                                  | Example                                                                                     |
|-------|--------------|--------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| stage | String       | Stage                                                        | `"one"`                                                                                     |
| block | BlockState[] | A block that will be limited in the possibility of placement | `[<blockstate:minecraft:deepslate:axis=y>, <blockstate:minecraft:grass_block:snowy=false>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block block);

PlayerStages.addBlockUse("one", <block:minecraft:deepslate>);
```
| Param | type   | Description                                            | Example                       |
|-------|--------|--------------------------------------------------------|-------------------------------|
| stage | String | Stage                                                  | `"one"`                       |
| block | Block  | A block that will be limited in the possibility of use | `<block:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, KnowTag<Block> block);

PlayerStages.addBlockUse("one", <tag:blocks:minecraft:dirt>);
```
| Param | type                 | Description                                            | Example                       |
|-------|----------------------|--------------------------------------------------------|-------------------------------|
| stage | String               | Stage                                                  | `"one"`                       |
| block | KnowTag<Block> block | A block that will be limited in the possibility of use | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block[] block);

PlayerStages.addBlockUse("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param | type    | Description                                            | Example                                                        |
|-------|---------|--------------------------------------------------------|----------------------------------------------------------------|
| stage | String  | Stage                                                  | `"one"`                                                        |
| block | Block[] | A block that will be limited in the possibility of use | `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, BlockState block);

PlayerStages.addBlockUse("one", <blockstate:minecraft:deepslate>);
```
| Param | type       | Description                                            | Example                            |
|-------|------------|--------------------------------------------------------|------------------------------------|
| stage | String     | Stage                                                  | `"one"`                            |
| block | BlockState | A block that will be limited in the possibility of use | `<blockstate:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, BlockState[] block);

PlayerStages.addBlockUse("one", [<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]);
```
| Param | type         | Description                                            | Example                                                                  |
|-------|--------------|--------------------------------------------------------|--------------------------------------------------------------------------|
| stage | String       | Stage                                                  | `"one"`                                                                  |
| block | BlockState[] | A block that will be limited in the possibility of use | `[<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block block);

PlayerStages.addBlockUse("one", <block:minecraft:deepslate>);
```
| Param | type   | Description                                            | Example                       |
|-------|--------|--------------------------------------------------------|-------------------------------|
| stage | String | Stage                                                  | `"one"`                       |
| block | Block  | A block that will be limited in the possibility of use | `<block:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, KnowTag<Block> block);

PlayerStages.addBlockUse("one", <tag:blocks:minecraft:dirt>);
```
| Param | type           | Description                                            | Example                       |
|-------|----------------|--------------------------------------------------------|-------------------------------|
| stage | String         | Stage                                                  | `"one"`                       |
| block | KnowTag<Block> | A block that will be limited in the possibility of use | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block[] block);

PlayerStages.addBlockUse("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param | type    | Description                                            | Example                                                        |
|-------|---------|--------------------------------------------------------|----------------------------------------------------------------|
| stage | String  | Stage                                                  | `"one"`                                                        |
| block | Block[] | A block that will be limited in the possibility of use | `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockBreak(String stage, BlockState block);

PlayerStages.addBlockBreak("one", <blockstate:minecraft:deepslate>);
```
| Param | type       | Description                                              | Example                            |
|-------|------------|----------------------------------------------------------|------------------------------------|
| stage | String     | Stage                                                    | `"one"`                            |
| block | BlockState | A block that will be limited in the possibility of break | `<blockstate:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockBreak(String stage, BlockState[] block);

PlayerStages.addBlockBreak("one", [<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]);
```
| Param | type         | Description                                              | Example                                                                  |
|-------|--------------|----------------------------------------------------------|--------------------------------------------------------------------------|
| stage | String       | Stage                                                    | `"one"`                                                                  |
| block | BlockState[] | A block that will be limited in the possibility of break | `[<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockBreak(String stage, Block block);

PlayerStages.addBlockBreak("one", <block:minecraft:deepslate>);
```
| Param        | type       | Description                                              | Example                       |
|--------------|------------|----------------------------------------------------------|-------------------------------|
| stage        | String     | Stage                                                    | `"one"`                       |
| block        | Block      | A block that will be limited in the possibility of break | `<block:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockBreak(String stage, KnowTag<Block> block);

PlayerStages.addBlockBreak("one", <tag:blocks:minecraft:dirt>);
```
| Param | type           | Description                                              | Example                       |
|-------|----------------|----------------------------------------------------------|-------------------------------|
| stage | String         | Stage                                                    | `"one"`                       |
| block | KnowTag<Block> | A block that will be limited in the possibility of break | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addBlockBreak(String stage, Block[] block);

PlayerStages.addBlockBreak("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param | type    | Description                                              | Example                                                        |
|-------|---------|----------------------------------------------------------|----------------------------------------------------------------|
| stage | String  | Stage                                                    | `"one"`                                                        |
| block | Block[] | A block that will be limited in the possibility of break | `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockExplosion(String stage, BlockState block);

PlayerStages.addBlockExplosion("one", <blockstate:minecraft:deepslate>);
```
| Param         | type           | Description                                              | Example                            |
|---------------|----------------|----------------------------------------------------------|------------------------------------|
| stage         | String         | Stage                                                    | `"one"`                            |
| block         | BlockState     | A block that cannot be blown up while there is no stage  | `<blockstate:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockExplosion(String stage, BlockState[] block);

PlayerStages.addBlockExplosion("one", [<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]);
```
| Param         | type         | Description                                              | Example                                                                  |
|---------------|--------------|----------------------------------------------------------|--------------------------------------------------------------------------|
| stage         | String       | Stage                                                    | `"one"`                                                                  |
| block         | BlockState[] | A block that cannot be blown up while there is no stage  | `[<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockExplosion(String stage, Block block);

PlayerStages.addBlockExplosion("one", <block:minecraft:deepslate>);
```
| Param       | type          | Description                                              | Example                        |
|-------------|---------------|----------------------------------------------------------|--------------------------------|
| stage       | String        | Stage                                                    | `"one"`                        |
| block       | Block         | A block that cannot be blown up while there is no stage  | `<block:minecraft:deepslate>`  |
<br>

```ts
PlayerStages.addBlockExplosion(String stage, KnowTag<Block> block);

PlayerStages.addBlockExplosion("one", <tag:blocks:minecraft:dirt>);
```
| Param | type           | Description                                             | Example                       |
|-------|----------------|---------------------------------------------------------|-------------------------------|
| stage | String         | Stage                                                   | `"one"`                       |
| block | KnowTag<Block> | A block that cannot be blown up while there is no stage | `<tag:blocks:minecraft:dirt>` |
<br>

```ts
PlayerStages.addBlockExplosion(String stage, Block[] block);

PlayerStages.addBlockExplosion("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param       | type          | Description                                              | Example                                                         |
|-------------|---------------|----------------------------------------------------------|-----------------------------------------------------------------|
| stage       | String        | Stage                                                    | `"one"`                                                         |
| block       | Block[]       | A block that cannot be blown up while there is no stage  |  `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addEffect(String stage, MobEffect effects, int level, ApplyType applyType);

PlayerStages.addEffect("one", <mobeffect:minecraft:luck>, 1, <constant:ps:applytype:less>);
```
| Param     | type      | Description                                         | Example                         |
|-----------|-----------|-----------------------------------------------------|---------------------------------|
| stage     | String    | Stage                                               | `"one"`                         |
| effects   | MobEffect | An effect that will not work until there is a stage | `<mobeffect:minecraft:luck>`    |
| level     | int       | Effect level                                        | `1`                             |
| applyType | ApplyType | Restriction condition                               | `<constant:ps:applytype:less>`  |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>


```ts
PlayerStages.addEffect(String stage, MobEffect[] effects, int level, ApplyType applyType);

PlayerStages.addEffect("one", [<mobeffect:minecraft:luck>, <mobeffect:minecraft:haste>], 1, <constant:ps:applytype:less>);
```
| Param     | type        | Description                                         | Example                                                     |
|-----------|-------------|-----------------------------------------------------|-------------------------------------------------------------|
| stage     | String      | Stage                                               | `"one"`                                                     |
| effects   | MobEffect[] | An effect that will not work until there is a stage | `[<mobeffect:minecraft:luck>, <mobeffect:minecraft:haste>]` |
| level     | int         | Effect level                                        | `1`                                                         |
| applyType | ApplyType   | Restriction condition                               | `<constant:ps:applytype:less>`                              |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>

```ts
PlayerStages.addEnchant(String stage, Enchantment enchantment, int level, ApplyType applyType);

PlayerStages.addEnchant("one", <enchantment:minecraft:looting>, 1, <constant:ps:applytype:less>);
```
| Param        | type        | Description                          | Example                           |
|--------------|-------------|--------------------------------------|-----------------------------------|
| stage        | String      | Stage                                | `"one"`                           |
| enchantment  | Enchantment | The enchantment that will be limited | `<enchantment:minecraft:looting>` |
| level        | int         | Enchantment level                    | `1`                               |
| applyType    | ApplyType   | Restriction condition                | `<constant:ps:applytype:less>`    |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>

```ts
PlayerStages.addEnchant(String stage, Enchantment[] enchantment, int level, ApplyType applyType);

PlayerStages.addEnchant("one", [<enchantment:minecraft:looting>, <enchantment:minecraft:flame>], 1, <constant:ps:applytype:less>);
```
| Param        | type          | Description                          | Example                                                             |
|--------------|---------------|--------------------------------------|---------------------------------------------------------------------|
| stage        | String        | Stage                                | `"one"`                                                             |
| enchantment  | Enchantment[] | The enchantment that will be limited | `[<enchantment:minecraft:looting>, <enchantment:minecraft:flame>] ` |
| level        | int           | Enchantment level                    | `1`                                                                 |
| applyType    | ApplyType     | Restriction condition                | `<constant:ps:applytype:less>`                                      |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>

```ts
PlayerStages.addEnchantAnvil(String stage, Enchantment enchantment, int level, ApplyType applyType);

PlayerStages.addEnchantAnvil("one", <enchantment:minecraft:looting>, 1, <constant:ps:applytype:less>);
```
| Param        | type        | Description                          | Example                           |
|--------------|-------------|--------------------------------------|-----------------------------------|
| stage        | String      | Stage                                | `"one"`                           |
| enchantment  | Enchantment | The enchantment that will be limited | `<enchantment:minecraft:looting>` |
| level        | int         | Enchantment level                    | `1`                               |
| applyType    | ApplyType   | Restriction condition                | `<constant:ps:applytype:less>`    |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>

```ts
PlayerStages.addEnchantAnvil(String stage, Enchantment[] enchantment, int level, ApplyType applyType);

PlayerStages.addEnchantAnvil("one", [<enchantment:minecraft:looting>, <enchantment:minecraft:flame>], 1, <constant:ps:applytype:less>);
```
| Param        | type          | Description                          | Example                                                             |
|--------------|---------------|--------------------------------------|---------------------------------------------------------------------|
| stage        | String        | Stage                                | `"one"`                                                             |
| enchantment  | Enchantment[] | The enchantment that will be limited | `[<enchantment:minecraft:looting>, <enchantment:minecraft:flame>] ` |
| level        | int           | Enchantment level                    | `1`                                                                 |
| applyType    | ApplyType     | Restriction condition                | `<constant:ps:applytype:less>`                                      |
```ts
<constant:ps:applytype:less>
<constant:ps:applytype:less_equal>
<constant:ps:applytype:greater>
<constant:ps:applytype:greater_equal>
<constant:ps:applytype:equal>
```
<br>


```ts
PlayerStages.addEntityDamage(String stage, EntityType<?> entityType);

PlayerStages.addEntityDamage("one", <entitytype:minecraft:cow>);
```
| Param        | type           | Description                        | Example                        |
|--------------|----------------|------------------------------------|--------------------------------|
| stage        | String         | Stage                              | `"one"`                        |
| entityType   | EntityType<?>  | A creature that cannot be damaged  | `<entitytype:minecraft:cow>`   |
<br>

```ts
PlayerStages.addEntityDamage(String stage, EntityType<?>[] entityType);

PlayerStages.addEntityDamage("one", [<entitytype:minecraft:cow>, <entitytype:minecraft:cat>]);
```
| Param        | type            | Description                        | Example                                                    |
|--------------|-----------------|------------------------------------|------------------------------------------------------------|
| stage        | String          | Stage                              | `"one"`                                                    |
| entityType   | EntityType<?>[] | A creature that cannot be damaged  | `[<entitytype:minecraft:cow>, <entitytype:minecraft:cat>]` |
<br>


```ts
PlayerStages.addTame(String stage, EntityType<?> entityType);

PlayerStages.addTame("one", <entitytype:minecraft:cow>);
```
| Param        | type           | Description                                    | Example                        |
|--------------|----------------|------------------------------------------------|--------------------------------|
| stage        | String         | Stage                                          | `"one"`                        |
| entityType   | EntityType<?>  | An animal that cannot be bred without a stage  | `<entitytype:minecraft:cow>`   |
<br>

```ts
PlayerStages.addTame(String stage, EntityType<?>[] entityType);

PlayerStages.addTame("one", [<entitytype:minecraft:cow>, <entitytype:minecraft:cat>]);
```
| Param        | type            | Description                                    | Example                                                    |
|--------------|-----------------|------------------------------------------------|------------------------------------------------------------|
| stage        | String          | Stage                                          | `"one"`                                                    |
| entityType   | EntityType<?>[] | An animal that cannot be bred without a stage  | `[<entitytype:minecraft:cow>, <entitytype:minecraft:cat>]` |
<br>

```ts
PlayerStages.addKey(String stage, String keys);

PlayerStages.addKey("one", "key.left");
```
| Param        | type           | Description                                    | Example                        |
|--------------|----------------|------------------------------------------------|--------------------------------|
| stage        | String         | Stage                                          | `"one"`                        |
| keys         | String         | The button to limit                            | `key.left`   |
Use command `/sdm dumps keybinds`
<br>

```ts
PlayerStages.addKey(String stage, String[] keys);

PlayerStages.addKey("one", ["key.left", "key.up"]);
```
| Param        | type            | Description                                    | Example                                                    |
|--------------|-----------------|------------------------------------------------|------------------------------------------------------------|
| stage        | String          | Stage                                          | `"one"`                                                    |
| keys         | String[]        | The button to limit                            | `["key.left", "key.up"]` |
Use command `/sdm dumps keybinds`
<br>