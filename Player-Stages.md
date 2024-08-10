To work, you need to import a package `import mods.playerstages.PlayerStages;`
<br>

PlayerStages.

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