## Description

The unify config can be used to configure the the way recipes are unified.

Location: `config/almostunified/unify.json`<br>
If you don't find the config, make sure you already loaded a world once.

## Explanation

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
      <td>List of mods defining the priority order for dominant items.<br>higher = more priority</td>
      <td>["minecraft", "kubejs", "crafttweaker", "create"]</td>
    </tr>
    <tr>
      <td>stoneStrata</td>
      <td>List of stone types used to filter different variants in recipe results.</td>
      <td>["nether", "deepslate", "granite", "diorite", "andesite"]</td>
    </tr>
    <tr>
      <td>tags</td>
      <td>List of tags used for unification.<br>Using <b>{material}</b> inside a tag will work as a placeholder for all materials from the materials list below.</td>
      <td>["forge:nuggets/{material}", "forge:ingots/{material}", "silicon"]</td>
    </tr>
    <tr>
      <td>materials</td>
      <td>List of the materials the <b>{material}</b> placeholder from above is replaced with.</td>
      <td>["iron", "gold", "emerald", "bronze"]</td>
    </tr>
    <tr>
      <td>priorityOverrides</td>
      <td>Override the priority mod for a specific tag.</td>
      <td>{"forge:ingots/tin": "mekanism"}</td>
    </tr>
    <tr>
      <td>ignoredTags</td>
      <td>List of tags to ignore for unification.<br>Placeholders like <b>{material}</b> can't be used here.</td>
      <td>["forge:nuggets/copper"]</td>
    </tr>
    <tr>
      <td>ignoredItems</td>
      <td>List of item IDs to ignore for unification.<br>supports regex</td>
      <td>["minecraft:iron_ingot"]</td>
    </tr>
    <tr>
      <td>ignoredRecipeTypes</td>
      <td>List of recipe types to ignore for unification.<br>supports regex</td>
      <td>["minecraft:smelting"]</td>
    </tr>
    <tr>
      <td>ignoredRecipes</td>
      <td>List of recipe IDs to ignore for unification.<br>supports regex</td>
      <td>["minecraft:iron_ingot_from_blasting"]</td>
    </tr>
    <tr>
      <td>hideJeiRei</td>
      <td>Whether items that are no longer in use are automatically hidden from JEI or REI</td>
      <td>true or false</td>
    </tr>
  </tbody>
</table>

## Tag Ownerships

todo

## Default Config

### Forge

```json
{
  "modPriorities": [
    "minecraft",
    "kubejs",
    "crafttweaker",
    "create",
    "thermal",
    "immersiveengineering",
    "mekanism"
  ],
  "stoneStrata": [
    "stone",
    "nether",
    "deepslate",
    "granite",
    "diorite",
    "andesite"
  ],
  "tags": [
    "forge:nuggets/{material}",
    "forge:dusts/{material}",
    "forge:gears/{material}",
    "forge:gems/{material}",
    "forge:ingots/{material}",
    "forge:raw_materials/{material}",
    "forge:ores/{material}",
    "forge:plates/{material}",
    "forge:rods/{material}",
    "forge:wires/{material}",
    "forge:storage_blocks/{material}",
    "forge:storage_blocks/raw_{material}"
  ],
  "materials": [
    "aeternium",
    "aluminum",
    "amber",
    "apatite",
    "bitumen",
    "brass",
    "bronze",
    "charcoal",
    "chrome",
    "cinnabar",
    "coal",
    "coal_coke",
    "cobalt",
    "constantan",
    "copper",
    "diamond",
    "electrum",
    "elementium",
    "emerald",
    "enderium",
    "fluorite",
    "gold",
    "graphite",
    "invar",
    "iridium",
    "iron",
    "lapis",
    "lead",
    "lumium",
    "mithril",
    "netherite",
    "nickel",
    "obsidian",
    "osmium",
    "peridot",
    "platinum",
    "potassium_nitrate",
    "ruby",
    "sapphire",
    "signalum",
    "silver",
    "steel",
    "sulfur",
    "tin",
    "tungsten",
    "uranium",
    "zinc"
  ],
  "priorityOverrides": {},
  "ignoredTags": [],
  "ignoredItems": [],
  "ignoredRecipeTypes": [
    "cucumber:shaped_tag"
  ],
  "ignoredRecipes": [],
  "itemsHidingJeiRei": true
}
```

### Fabric

```json
{
  "modPriorities": [
    "minecraft",
    "kubejs",
    "crafttweaker",
    "create",
    "thermal",
    "immersiveengineering",
    "mekanism"
  ],
  "stoneStrata": [
    "stone",
    "nether",
    "deepslate",
    "granite",
    "diorite",
    "andesite"
  ],
  "tags": [
    "c:nuggets/{material}",
    "c:dusts/{material}",
    "c:gears/{material}",
    "c:gems/{material}",
    "c:ingots/{material}",
    "c:raw_materials/{material}",
    "c:ores/{material}",
    "c:plates/{material}",
    "c:rods/{material}",
    "c:wires/{material}",
    "c:storage_blocks/{material}",
    "c:storage_blocks/raw_{material}",
    "c:{material}_nuggets",
    "c:{material}_dusts",
    "c:{material}_gears",
    "c:{material}_gems",
    "c:{material}_ingots",
    "c:{material}_raw_materials",
    "c:{material}_ores",
    "c:{material}_plates",
    "c:{material}_rods",
    "c:{material}_wires",
    "c:{material}_storage_blocks",
    "c:raw_{material}_storage_blocks"
  ],
  "materials": [
    "aeternium",
    "aluminum",
    "amber",
    "apatite",
    "bitumen",
    "brass",
    "bronze",
    "charcoal",
    "chrome",
    "cinnabar",
    "coal",
    "coal_coke",
    "cobalt",
    "constantan",
    "copper",
    "diamond",
    "electrum",
    "elementium",
    "emerald",
    "enderium",
    "fluorite",
    "gold",
    "graphite",
    "invar",
    "iridium",
    "iron",
    "lapis",
    "lead",
    "lumium",
    "mithril",
    "netherite",
    "nickel",
    "obsidian",
    "osmium",
    "peridot",
    "platinum",
    "potassium_nitrate",
    "ruby",
    "sapphire",
    "signalum",
    "silver",
    "steel",
    "sulfur",
    "tin",
    "tungsten",
    "uranium",
    "zinc"
  ],
  "priorityOverrides": {},
  "ignoredTags": [],
  "ignoredItems": [],
  "ignoredRecipeTypes": [],
  "ignoredRecipes": [],
  "itemsHidingJeiRei": true
}
```
