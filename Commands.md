# Player Commands
- The command is `pets` (alias `pet`) with the permission `petsplugin.pets`
- All commands require permission to use which follows the format `petsplugin.pets.command` where command is the name of the command
  - `pets` Opens the pet selection menu (no arguments)
  - `pets help` Opens the help menu
  - `pets list` Opens the pets list main menu

# Admin Commands
- The base command is `petsadmin` with the permission `petsplugin.petsadmin`
- All commands require permission to use which follows the format `petsplugin.petsadmin.command` where command is the name of the command
  - `petsadmin addItem <player> <petID> <menuID> [xp]` Adds a pet to the player's /rew pages inventory (RewardsInventory)
  - `petsadmin confirm` Confirm an action
  - `petsadmin deselect <player>` Force deselect a pet (deletes if one was selected). This is probably in development situations
  - `petsadmin give <player> <petID> [xp]` Gives a pet to the player
  - `petsadmin help` Opens the help menu
  - `petsadmin info` Print out a pet's data
  - `petsadmin list` Opens the pet list menu
  - `petsadmin reload [arg]` Reloads this plugin or a specified portion
  - `petsadmin resetData` Deletes all selected pets from the database
  - `petsadmin rewardInfo <petID> <rewardID>` Print out a pet's reward information
  - `petsadmin setXP <xp>` Update your held pet's total experience. This will update the pet's name and lore placeholders