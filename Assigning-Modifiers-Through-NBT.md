# Assigning Modifiers Through NBT
Modifiers function off of NBT data, so adding a modifier to an item is just as easy as giving it a NBT tag! There's currently four types of tags; Randomize, Rarity, Rarity Weight, and Modifier.

### Randomize Tag
The Randomize tag is used to tell the mod to randomize the item's modifier and rarity, Ex: `dmcloot.randomize:true`. If the item has already been randomized, this value will be false.

### Rarity Tag
The Rarity tag is used to specify what rarity you want the Item to generate as, Ex: `dmcloot.rarity="epic"`. **This tag requires Randomize to be true**. The current supported rarities are:
* "common"
* "uncommon"
* "rare"
* "epic"
* "legendary"
* "mythic"

### Rarity Weights Tag
Rarity weights is to specify what chance each rarity has of being on this item. For example if you wanted an item to have a 50% chance of being Legendary and a 50% chance of being Mythic, you would set the tag to `dmcloot.rarity_weights="0,0,0,0,1,1"`. **This tag requires Randomize to be true**.

Each number corresponds to the rarity from least to most rare (first being Common and last being Mythic). Note that these **are not percentages**, the weights are relative to each other, so a value of `"5,5,5,5,5,5"` is the same even chance as `"13,13,13,13,13,13"`. With the exception being zero.

### Modifier Tags
Modifier tags add a modifier directly to an item. All modifiers by default take a value of integer, though how this value is used is up to the modifier.
An example of adding 75% lifesteal to an item would be `dmcloot.lifesteal=75` (Note: this is before the global rarity strength multiplier)

