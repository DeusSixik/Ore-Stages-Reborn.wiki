To work, you need to import a package `import mods.playerstages.PlayerStages;`
<br>

```ts
PlayerStages.addArmor(String stage, ItemStack item);

PlayerStages.addArmor("one", <item:minecraft:iron_chestplate>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| item         | ItemStack | An item that will be restricted | `<item:minecraft:iron_chestplate>` |
<br>

```ts
PlayerStages.addArmor(String stage, ItemStack[] items);

PlayerStages.addArmor("one", [<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| items         | ItemStack[] | An item that will be restricted | `[<item:minecraft:iron_chestplate>, <item:minecraft:iron_chestplate>]` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, Block block);

PlayerStages.addBlockPlace("one", <block:minecraft:grass_block>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block       | A block that will be limited in the possibility of placement | `<block:minecraft:grass_block>` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, Block[] block);

PlayerStages.addBlockPlace("one", [<block:minecraft:grass_block>, <block:minecraft:deepslate>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block[]       | A block that will be limited in the possibility of placement | `[<block:minecraft:grass_block>, <block:minecraft:deepslate>]` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, BlockState block);

PlayerStages.addBlockPlace("one", <blockstate:minecraft:deepslate:axis=y>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState  | A block that will be limited in the possibility of placement | `<blockstate:minecraft:deepslate:axis=y>` |
<br>

```ts
PlayerStages.addBlockPlace(String stage, BlockState[] block);

PlayerStages.addBlockPlace("one", [<blockstate:minecraft:deepslate:axis=y>, <blockstate:minecraft:grass_block:snowy=false>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState[]  | A block that will be limited in the possibility of placement | `[<blockstate:minecraft:deepslate:axis=y>, <blockstate:minecraft:grass_block:snowy=false>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block block);

PlayerStages.addBlockUse("one", <block:minecraft:deepslate>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block       | A block that will be limited in the possibility of use | `<block:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block[] block);

PlayerStages.addBlockUse("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block[]       | A block that will be limited in the possibility of use | `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, BlockState block);

PlayerStages.addBlockUse("one", <blockstate:minecraft:deepslate>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState       | A block that will be limited in the possibility of use | `<blockstate:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, BlockState[] block);

PlayerStages.addBlockUse("one", [<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | BlockState[]       | A block that will be limited in the possibility of use | `[<blockstate:minecraft:deepslate>, <blockstate:minecraft:grass_block>]` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block block);

PlayerStages.addBlockUse("one", <block:minecraft:deepslate>);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block       | A block that will be limited in the possibility of use | `<block:minecraft:deepslate>` |
<br>

```ts
PlayerStages.addBlockUse(String stage, Block[] block);

PlayerStages.addBlockUse("one", [<block:minecraft:deepslate>, <block:minecraft:grass_block>]);
```
| Param         | type        | Description | Example |
| ------------- | ----------- | ----------- | ------- |
| stage         | String      | Stage       | `"one"`   |
| block         | Block[]       | A block that will be limited in the possibility of use | `[<block:minecraft:deepslate>, <block:minecraft:grass_block>]` |
<br>