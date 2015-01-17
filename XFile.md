# .x File  
## Requirements:  
* FileName = (gamename).x(player number)  
* JSON  


***

## Contents:

playerName : (playerName),  
currentYear : (submissionYear),  

.  
.  
NewShipDesign : { all info captured in ShipDesign notes from file stars_shipdesign},  
RemoveShipDesign : [ShipDesign number],  
.  





***

## .x file => from Client to StarsCoreEngine
* The .x file should only contain orders and any in-game messages.
* While the user will generate game actions somewhat arbitrarily, the game needs to generate the activities according to the Order of Events. 
  * I think this means that each player action must be ordered - sequentially. 
  * and roughly grouped according to the Order of Events.
  * So if a user Waypoint 0 loads 50kt colonist to FleetID ###, does a bunch of other activities, and then changes the number of colonists to 25kt loaded -> When the game generates, it will first load 50kt, then change to 25kt colonists. 
  