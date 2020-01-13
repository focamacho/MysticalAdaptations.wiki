* **Add Extractor Recipe**

`mods.mysticaladaptations.SeedExtractor.addExtractorRecipe(String[] inputs, IItemStack result, int tier);`

* **Remove Extractor Recipe**

`mods.mysticaladaptations.SeedExtractor.removeExtractorRecipe(IItemStack result);`


* _**Script examples:**_
* **Block Example:**

`mods.mysticaladaptations.SeedExtractor.removeExtractorRecipe(<mysticalagriculture:dirt_seeds>);`

`mods.mysticaladaptations.SeedExtractor.addExtractorRecipe(["minecraft:grass"], <mysticalagriculture:dirt_seeds>, 1);`

* **Entity Example:**

`mods.mysticaladaptations.SeedExtractor.removeExtractorRecipe(<mysticalagradditions:nether_star_seeds>);`

`mods.mysticaladaptations.SeedExtractor.addExtractorRecipe(["entity:minecraft:wither"], <mysticalagradditions:nether_star_seeds>, 6);`

* **Random Example:**

`mods.mysticaladaptations.SeedExtractor.addExtractorRecipe(["entity:minecraft:pig", "minecraft:cactus", "minecraft:water"], <minecraft:golden_apple>, 3);`