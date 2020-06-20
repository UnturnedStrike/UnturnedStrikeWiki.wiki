## Player Commands
**Name:** team  
**Description:** Opens teams UI  
**Usage:** `/team`
***
**Name:** buy  
**Description:** Opens buy menu UI  
**Usage:** `/b`
***
**Name:** changeteam  
**Description:** Changes player's team to opposite one  
**Usage:** `/changeteam`
***
 **Name:** teams  
**Description:** Displays available teams and current team members  
**Usage:** `/teams`

## Admin Commands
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
**Name:** addweapon  
**Description:** Adds items and (optional) gun in your inventory to WeaponsData    
**Usage:** `/aw <price>`
* _price_ - should be non decimal, integer  
***
**Name:** removeweapon  
**Description:** Removes weapon with specified ID  
**Usage:** `/rw <ID>` 

