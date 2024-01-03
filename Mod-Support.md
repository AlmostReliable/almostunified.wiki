> This page gives an overview of some special mods that are either unsupported or need special treatment to work with the mod.

# Mods needing special Treatment

**Note:**<br>
Not all configs are located inside the config directory of your Minecraft instance. If you can't find the mentioned configs, make sure to search the subdirectories as well.<br>
When there is a server config being mentioned, those are usually located inside the world's config directory: `YOUR_INSTANCE/saves/YOUR_WORLD/serverconfig`

Almost Unified configs are always located in `config/almostunified`.

## Botania

Most recipes work fine. Only the OreChid flower needs a bit of tweaking to generate the right ores.<br>
Since Almost Unified isn't tweaking ore generation, it's your choice what you put there. If you disabled all ore generation except from a mod like Thermal, make sure the mod with the highest priority will be Thermal as well.

Open the `botania-common.toml` and adjust the `orechidPriorityMods` list.

## Chisels and Bits

The mod adds the `storage_blocks/copper` tag to the Cut Copper block. This results in the Cut Copper being picked as the priority item and also introduces a dupe bug in the Stonecutter. To fix it, remove the tag from the Cut Copper block.

The issue is tracked [here](https://github.com/ChiselsAndBits/Chisels-and-Bits/issues/1001).

## Immersive Engineering

While the majority of the recipes work fine, the config needs a bit of tweaking to work as intended.

Open the `immersiveengineering-common.toml` and make sure the `preferredOres` list has the same order as the `modPriorities` list in the `unify.json` config from Almost Unified.<br>
This ensures that the ores dug by the excavator use the correct mod.

To make the recycling feature of the Arc Furnace work with the resource list you want, open the `immersiveengineering-server.toml` and use the search function of your editor to find `immersiveengineering/recipes/arc_recycling_list.json`.<br>
Read the instructions and make the changes as you wish.

## Industrial Revolution

The mod is using the wrong recipe JSON key for smelting and blasting recipes. It uses `cookingTime` instead of `cookingtime` which is also ignored by Mojang so it isn't taken into account.

Due to the incorrect JSON key, recipes from the mod are not properly detected as duplicates. To fix this, you have to ignore the `cookingTime` key inside your `duplicates.json` config.

The issue is tracked [here](https://github.com/GabrielOlvH/Industrial-Revolution/issues/498).

## Mystical Agriculture (Cucumber)

If you are getting errors in your `latest.log` about a `ShapedTagRecipe`, make sure that the recipe type `cucumber:shaped_tag` is added to the `ignoredRecipeTypes` list inside the `unify.json` config. It should be included by default.

## Productive Bees

To make bees give the preferred output, open the `productivebees-server.toml` and make sure the `preferredTagSource` list has the same order as the `modPriorities` list in the `unify.json` config from Almost Unified.

## Tinkers Construct (Mantle)

The mod is using the library Mantle to specify some recipe-related resources.

To make it work properly with Almost Unified, open the `mantle-server.toml` and make sure the `tagPreferences` list has the same order as the `modPriorities` list in the `unify.json` config from Almost Unified.

# Unsupported Mods

## Blue Skies

Completely unsupported.

The mod bypasses the vanilla system for recipes. It's closed source and licensed all rights reserved. It's a weird mix of dummy recipes types and recipe manager mixins to inject their recipes on the fly.

## Embers Rekindled

Mostly supported.<br>
Exceptions are the stamping recipes and tag stamping recipes.

The mod developer uses a unique JSON serialization which we can't unify even with special handling. They are not interested in changing it nor accept any pull requests to fix this. They use separate recipe types for the same recipes to have tag-based outputs but then serialize them to a primitive so we can't replace anything. As of right now, they are also not interested in a pull request adding Almost Unified integration to their mod directly.

## IndustrialCraft 2 Classic

Completely unsupported.

The mod bypasses the vanilla systems for recipes and loot. It's closed source and licensed all rights reserved. The authors show no interest in being compatible with other mods. There is nothing we can do about that.

## Oreganized Mod

Mostly supported.<br>
Exceptions are the cauldron recipes.

The author decided to hardcode the Cauldron recipes so Almost Unified can't modify them. If you want to use the mod, this is fine but you probably need to give it priority so their materials are used which are compatible with the Cauldron.
