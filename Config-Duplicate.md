The unify config is located at `config/almostunified/duplicates.json` and is used to configure how duplicates should be handled after unification. If you don't find the config, make sure you already loaded a world once.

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
    <td>ignoredRecipeTypes</td>
    <td>List of recipe types which should be ignored</td>
    <td>["minecraft:smelting"]</td>
  </tr>
  <tr>
    <td>ignoredRecipes</td>
    <td>List of recipe ids which should be ignored</td>
    <td>["minecraft:iron_ingot_from_blasting"]</td>
  </tr>
  <tr>
    <td>defaultDuplicateRules</td>
    <td>How recipes should be handled per default</td>
    <td>See below</td>
  </tr>
  <tr>
    <td>overrideDuplicateRules</td>
    <td>Override rules for specific recipe types</td>
    <td>See below</td>
  </tr>
</tbody>
</table>

## `defaultDuplicateRules`
The field `ignoredFields` just describe which fields should be completely ignored when comparing two recipes to find the duplicate. E.g. for `conditions` this is useful because recipes may be equal but one recipe only loads under specific conditions but we met this conditions anyways. 

In `rules` we want to set up how the recipes should be handled if they are equal. The key (e.g `cookingtime`) describes the field name in the recipe json. Currently possible values for the rules are `HigherRule` and `LowerRule`. The `HigherRule` will choose the recipe with the higher value for the field and the `LowerRule` will choose the recipe with the lower value for the field. This is useful when two recipes have the input and output but different `cookingtime` (as an example) and we want to choose the recipe where the `cookingtime` is higher. 
```json
  "defaultDuplicateRules": {
    "ignoredFields": [
      "conditions"
    ],
    "rules": {
      "cookingtime": "HigherRule",
      "energy": "HigherRule",
      "experience": "HigherRule"
    }
  },
```

## `overrideDuplicateRules`
You also can override recipe types to follow different rules. E.g. for the `minecraft:smelting` recipe type we want to ignore the `cookingtime` field and just choose the recipe with the higher `experience` value. 
```json
  "overrideDuplicateRules": {
    "minecraft:smelting": {
      "ignoredFields": [
        "cookingtime"
      ],
      "rules": {
        "experience": "HigherRule"
      }
    }
  }
```