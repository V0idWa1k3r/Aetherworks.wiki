Aetherworks now includes [CraftTweaker](https://minecraft.curseforge.com/projects/crafttweaker) support! The following functions are avaiable:

# Metal Former

## mods.aetherworks.MetalFormer.addRecipe(input, fluid, output, temperature)

Adds a new recipe for the Metal Former.

input - an input ItemStack. That is the item that is inserted into the metal former.

fluid - the fluid FluidStack. This is the fluid that is consumed during processing.

output - an output ItemStack. This is the result of the recipe.

temperature - an integer. This is the minimal required temperature of the forge to start processing.



## mods.aetherworks.MetalFormer.removeRecipesByOutput(output)

Removes all recipes with output matching the given parameter from the metal former.

output - an output ItemStack. This is the result of the recipe.



## mods.aetherworks.MetalFormer.removeRecipesByInput(IItemStack input)

Removes all recipes with input matching the given parameter from the metal former.

output - an input ItemStack. This is the item that is initially inserted into the metal former.



## mods.aetherworks.MetalFormer.removeRecipe(input, output)

Removes the recipe matching given input and output.

input - an input ItemStack. This is the item that is initially inserted into the metal former.

output - an output ItemStack. This is the result of the recipe.



# Aetherium Forge Anvil

## mods.aetherworks.Anvil.addRecipe(input, output, temperatureMin, temperatureMax, embersPerHit, difficulty, hitsRequired, temperatureFluctuation)

Adds a new recipe for the anvil.

input - an input ItemStack. This is the item that is inserted into the anvil.

output - an output ItemStack. This is the result of the recipe.

temperatureMin - an integer. This is the minimal required temperature to start processing.

temperatureMax - an integer. This is the maximum required temperature.

embersPerHit - an integer. This is the amount of embers subtracted from the forge core every time an anvil is hit with a hammer.

difficulty - an integer. This is the difficulty of the recipe. Higher values will make the amount of time given to the player to hit the anvil with the hammer decrease and will increase the rate at which the anvil must be hit.
hitsRequired - an integer. The amount of hits required to finish processing.

temperatureFluctuation(optional, defaults to 0) - a float. The amount of degrees added or subtracted from the forge every time an anvil is hit with the hammer.



## mods.aetherworks.Anvil.removeRecipesByInput(input)

Removes all recipes with input matching the given parameter from the anvil.

output - an input ItemStack. This is the item that is initially inserted into the anvil.



## mods.aetherworks.Anvil.removeRecipesByOutput(output)

Removes all recipes with output matching the given parameter from the anvil.

output - an output ItemStack. This is the result of the recipe.



## mods.aetherworks.Anvil.removeRecipe(input, output)

Removes the recipe matching given input and output.

input - an input ItemStack. This is the item that is initially inserted into the anvil.

output - an output ItemStack. This is the result of the recipe.


