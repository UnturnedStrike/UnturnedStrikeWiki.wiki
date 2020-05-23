## Admin Set Up Commands
**Name:** setspawn  
**Description:** Adds a new player spawn in the caller's current position  
**Usage:** `/setspawn <EPlayerSpawnType>`  
* _EPlayerSpawnType:_ Terrorist, CounterTerrorist, Lobby
***
**Name:** setnode  
**Description:** Sets a new node in the caller's current position (2 nodes they are required for `makeregion` command)  
**Usage:** `/setnode`  
***
**Name:** makeregion  
**Description:** Creates a new region of last 2 nodes. It will fail if you didn't set two nodes before.    
**Usage:** `/makeregion <name> <height>`    
***
**Name:** addweaponcategory  
**Description:** Adds a new weapon category, you may only have up to 6 weapon categories!   
**Usage:** `/awc <name>`  
***
**Name:** removeweaponcategory  
**Description:** Removes a weapon category (and all weapons in it!!!) with given name    
**Usage:** `/rwc <name>`    
***
**Name:** addweapon  
**Description:** Adds a new weapon to specified category    
**Usage:** `/aw <category> <name> <price> [EWeaponDestiny] [multiplier]`
* _price_ - should be non decimal, integer  
* _EWeaponDestiny:_ Both, Terrorists, CounterTerrorists (default: Both)
* _multiplier_ (default: 1.0)
***
**Name:** removeweapon  
**Description:** Removes weapon with given name from category    
**Usage:** `/rw <category> <name>`    
***

