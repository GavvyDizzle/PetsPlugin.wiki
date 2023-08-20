# Player Commands
- The command is `pets` (alias `pet`) with the permission `petsplugin.pets`
- The only command requires no arguments and it opens the pet selection menu
  - This permission should be given since players have permission to edit the menu without opening it

# Admin Commands
- The base command is `petsadmin` with the permission `petsplugin.petsadmin`
- All commands require permission to use which follows the format `petsplugin.petsadmin.command` where command is the name of the command
- `petsadmin addItem <player> <petID> <menuID> [xp]` Adds a pet to the player's /rew pages inventory
- `petsadmin confirm` Confirm an action
- `petsadmin give <player> <petID> [xp]` Gives a pet to the player
- `petsadmin help` Opens the help menu
- `petsadmin info` Print out a pet's data
- `petsadmin list` Opens the pet list menu
- `petsadmin reload [arg]` Reloads this plugin or a specified portion
- `petsadmin resetData` Deletes all selected pets from the database
- `petsadmin rewardInfo <petID> <rewardID>` Print out a pet's reward information