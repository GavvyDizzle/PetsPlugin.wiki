# Introduction
The [example pet](https://github.com/GavvyDizzle/PetsPlugin/blob/master/default_configs/example_pet.yml) should contain all of the reference information needed to create a new pet  
* Each pet is created by defining a new `.yml` file in the `PetsPlugin/pets` directory
  * All sub-folders in this directory will be parsed as well

# Levels
* Each pet has its own leveling system. This can be duplicated across all pets, or differ between them. It is up to you!
* You can specify the min/max level of the pet
  * Making the min/max the same will not allow the pet to level up
* The `amounts` section requires you to define `maxLevel - minLevel` values. These determine how much xp each level takes to complete
  * If you do not specify enough levels, a warning will print in the console

# Boosts
There are 5 types of boosts available. A pet can have an unlimited number of boosts attached to it
* `DAMAGE` Multiply damage dealt to all entities or the type(s) you specify
* `DOUBLE_REWARD` A percent chance to give 2 rewards instead of 1 (MineRewards _private_)
* `GENERAL_REWARD` Increase the chance to find rewards (MineRewards _private_)
* `ENCHANT` Increase activation chance of all or specified enchants (PrisonEnchants _private_)
* `POTION_EFFECT` Apply an infinite potion effect
* `XP` Increase experience earned (PlayerLevels _private_)  
* All boosts except `POTION_EFFECT` accept an equation to determine the boost amount. The variable `x` is replaced with the pet's level

# Rewards
Each pet has its own reward system. This allows an equipped pet to run commands when blocks are broken or when mobs are killed
* The `rewardChance` field is the chance to give out a reward when requirements are met. This value must be between 0 and 1 [0,1]
* `MINE` Give a reward when a block is broken directly by a player in a mine (PrisonMines - My public mines plugin)
* `KILL` Give a reward when a mob is killed by a player
  * When giving a reward, the plugin will send any `messages` before sending the `commands`

# Pet Item
This is the item that players will receive in-game when interacting with this pet
- This section parses special placeholders. These are only usable in the lore of the item except for `{lvl}`
  - `{lvl}` The current level
  - `{next_lvl_xp}` The total experience needed to reach the next level
  - `{xp}` How much experience the pet has gathered since reaching this level
  - `{xp_remaining}` The amount of experience still needed to reach the next level
  - `{percent}` The percent of the way to the next level (2 decimal places max)
  - `{boost_x}` Gets the boost amount for boost ID `x` at the pet's current level

# Menu Item
Each pet has a special section, which is used when the pet is displayed in a menu (this is different from the pet item players can obtain).
- This section parses special placeholders. These are only usable in the lore of the item
  - `{max_level}` The max level of the pet
  - `{boost_x_y}` Gets the boost amount for boost ID `x` at level `y`