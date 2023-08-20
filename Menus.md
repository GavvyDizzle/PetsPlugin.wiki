All menus are entirely customizable. Check out the example [menus.yml](https://github.com/GavvyDizzle/PetsPlugin/blob/master/default_configs/menus.yml) file.

# Pet Selection Menu
This is a very simple menu that is used to store/retrieve pets
- You can edit the placement of the "pet" slot
- You can define one "help" item which is meant to contain information for the player

# Pet Menu System
Now the fun stuff! You are able to define unlimited menus which contain the pets you have created

### Item Types
Four item types are supported. Check out the example file for proper syntax
- `BACK` A simple item that brings the player back to the main menu when clicked (unable to be put in the main menu)
- `ITEM` Contains text. Does nothing when clicked 
- `LINK` Define an item that opens another menu when clicked
- `PET` Places the pet's "menu item" in this location

### Menus Explained
- The main menu is always opened first when running the menu open command. Back buttons always go back to this menu
- You are able to define submenus that are accessible via `LINK` items
- This menu system lends itself to organization, so keep it organized for your players
