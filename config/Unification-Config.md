The unify config can be used to configure the unification process.

Location: `config/almostunified/unify.json`<br>
If you don't find the config, make sure you already loaded a world once.

<table>
  <thead>
    <tr>
      <th>Key</th>
      <th>Description</th>
      <th>Example</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>modPriorities</td>
      <td>List of mods to define a priority for the items to choose from.</td>
      <td>["minecraft", "kubejs", "crafttweaker", "create", "thermal", "immersiveengineering", "mekanism"]</td>
    </tr>
    <tr>
      <td>stoneStrata</td>
      <td>List of stone types which are used to filter out different stone types in recipe results.</td>
      <td>["nether", "deepslate", "granite", "diorite", "andesite"]</td>
    </tr>
    <tr>
      <td>tags</td>
      <td>List of tags that should be used for unification.<br>Using <b>{material}</b> inside a tag will work as a placeholder for all materials.</td>
      <td>["forge:nuggets/{material}", "forge:ingots/{material}", "silicon"]</td>
    </tr>
    <tr>
      <td>materials</td>
      <td>List of the materials to unify.</td>
      <td>["iron", "gold", "emerald", "bronze"]</td>
    </tr>
    <tr>
      <td>priorityOverrides</td>
      <td>Override the priority mod for a specific tag.</td>
      <td>{"forge:ingots/tin": "mekanism"}</td>
    </tr>
    <tr>
      <td>ignoredTags</td>
      <td>List of tags to ignore for unification. Placeholders like <b>{material}</b> can't be used here.</td>
      <td>["forge:nuggets/copper"]</td>
    </tr>
    <tr>
      <td>ignoredRecipeTypes</td>
      <td>List of recipe types to ignore for unification.</td>
      <td>["minecraft:smelting"]</td>
    </tr>
    <tr>
      <td>ignoredRecipes</td>
      <td>List of recipe ids to ignore for unification.</td>
      <td>["minecraft:iron_ingot_from_blasting"]</td>
    </tr>
    <tr>
      <td>hideJeiRei</td>
      <td>Hide all items in JEI or REI which were replaced through unification.</td>
      <td><b>true</b> or <b>false</b></td>
    </tr>
  </tbody>
</table>
