The duplicates config can be used to configure how duplicate recipes should be handled after the unification process.

Location: `config/almostunified/duplicates.json`<br>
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
      <td>ignoredRecipeTypes</td>
      <td>List of recipe types which should be ignored.</td>
      <td>["minecraft:smelting"]</td>
    </tr>
    <tr>
      <td>ignoredRecipes</td>
      <td>List of recipe ids which should be ignored.</td>
      <td>["minecraft:iron_ingot_from_blasting"]</td>
    </tr>
    <tr>
      <td>defaultDuplicateRules</td>
      <td>How recipes should be handled per default.</td>
      <td>See below</td>
    </tr>
    <tr>
      <td>overrideDuplicateRules</td>
      <td>Override rules for specific recipe types.</td>
      <td>See below</td>
    </tr>
  </tbody>
</table>

## `defaultDuplicateRules`

The field `ignoredFields` describes which fields should be completely ignored when comparing two recipes to find the duplicate, e.g. `conditions`. This is useful because recipes may be equal but one recipe may only load under specific conditions even though the condition is met anyways.

`rules` defines how recipes should be handled if they are considered equal. The key (e.g. `cookingtime`) describes the field name inside the recipe JSON. Currently, possible values for the rules are `HigherRule` and `LowerRule`. The `HigherRule` will choose the recipe with the higher value for the field and the `LowerRule` will choose the recipe with the lower value for the field. This is useful when two recipes have the same input and output but different `cookingtime` and the recipe where the `cookingtime` is higher should be preferred.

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

Recipe types can be overridden to follow different rules, e.g. for the `minecraft:smelting` recipe type, ignore the `cookingtime` field and just choose the recipe with the higher `experience` value.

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
