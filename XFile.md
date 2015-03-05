# .x File  
## Requirements:  
* FileName = (gamename).x(player number)  
* JSON  
* ProductionQ Requirements:   
  * ProductionQ items must have unique id's (i.e. keys)  
  * Client is required to provide a unique identifier for each productionQ item per colony  
  * ProductionQ item "productionID"'s are not changed (productionID's are keys of items that can be produced by player - a composite of items and ship designs keys)   
  * Client is required to filter production Items producable by a Colony based on colony limitations   
  * If user modifies the productionOrder, Client needs to submit the entire productionOrder. If anything is missing from the order, it will be deleted from the Q  



***

## Contents:

x-file is specified in **game_xfile.py** in the method **xfile_TEMPLATE()**.
Referencing the file and method or calling the method will return an example JSON object with defined methods.


***  

## StarsCoreEngine Assumptions  
* ProductionQ assumes that the entries in a colony's ProductionQ file are valid. mFile will provide a comprehensive ValidProductionItems list. Client has responsibility to 'filter' ValidProductionItems list. (i.e. follow the ship mass build limitations of the star dock; AR cannot build Planetary Installations )


***  

## .x file => from Client to StarsCoreEngine
* The .x file should only contain orders and any in-game messages.
* While the user will generate game actions somewhat arbitrarily, the game needs to generate the activities according to the Order of Events. 
  * I think this means that each player action must be ordered - sequentially. 
  * and roughly grouped according to the Order of Events.
  * So if a user Waypoint 0 loads 50kt colonist to FleetID ###, does a bunch of other activities, and then changes the number of colonists to 25kt loaded -> When the game generates, it will first load 50kt, then change to 25kt colonists. 