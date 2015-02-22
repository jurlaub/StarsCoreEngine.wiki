This list seems more actionable:

1. [x] Capture standard universe data and add to game dictionary 
  * [x] universe_data captures a dictionary of standard dictionary
1. [x] Create Universe Space Objects (Planets) from universe data
1. [x] Pickle universe data to and from file 
1. [x] Generate Universe/game from cmd line to .hst file
1. [x] Generate Universe/game from cmd line using a settings file (setup?)
  *  [x] at first trust the game host to correctly format the game settings file
  *  [x] Future versions would include data validation matched against the game standard
    * [x] validate that a key in the file exists in Component. 
    * [ ] validate that a value follows the format 
1. [x] Capture race data in a player object and add to game dictionary
1. [x] Clarify RaceData object structure
1. [x] Setup player HW Space Object
  1. [x] During Player Setup, HW is generated. 
  1. HW minConc + surface Min values are identical for each player
  1. [x] HW is a Colonized Planet Space Object
  1. [x] HW is added to the universe Space Objects
  1. HW cannot be too close to existing Space Objects
  1. [x] HW is added the Colonized list housed in Player area
1. [x] Player colonized planets (currently hw) pop growth by year
1. [x] Colonized planet total resources (basic, factories not included)
1. [x] Generate .xy file (JSON)
1. [x] Setup Order of Events Controller Module
1. [x] Establish game engine turn generation by year. (Follows Order of Events)
  * Pickle functions use [Python 3.4 12.3 shelve module](https://docs.python.org/3.4/library/shelve.html#module-shelve) to test for current game year? 
1. [x] Generate Game Turn generation from cmd line (default = 1; or by n turns) 
1. [x] Game files and Player turn files only updated 1x at end of n turns. (upper bound? turn safety?)
1. [x] Capture Tech tree from game start
1. [x] Capture game tech tree variation 
  1. [x] custom tech tree option - saved in JSON file 
  1. [x] combine any customization with tech tree  
1. [x] .xy file captures tech tree -standard or custom -
1. [x] Defined Research Object and structure - Rough 'skeleton'  
1. [x] Defined ProductionQ structure - Rough 'skeleton'  
1. [x] Cleaning up Player object     
  
---   


1. **(ju currently working on)** ProductionQ  
  * [x] xfile orders 
  * ProductionQ addToQueue AND-OR xfileDataToQueue  
  * que behaves as expected  
  * produces ship token as expected
  * ship token added appropriately ( call fleet or token method)
  * (other items that are produced will be addressed later)
1.  **(on deck)** Flow from .x file ShipDesign => generates a new ShipDesign object => creating a token object and generating a fleet; the same flow except source from the game start template
1. **(on deck)** generate generic starting fleet
  1. **(on deck)**fleet Unique Identifier (globally unique) that can simply identify fleet owner
  1. starting fleet objects for player in standard template

1. Token/Fleets  
  * Unique Identifier
  * update location in universe
  * update fleet/token values
  * ship added to token (token and fleet values updated)
  * ship removed from token (token and fleet values updated)
  * token is added to fleet (fleet values updated)
  * token is removed from fleet (fleet values updated)
  * Calculate fleet mass
  * (plumb in) cloaking update
  * xfile orders
  * file structure
  * fleet movement  


---  

1. generate fleet movement by year  
1. [x] Player starting tech levels based on race/game startup file
1. Player tech research by year setting 
1. Player tech research gain by year 
1. [x] Player tech level research orders (order in which to gain tech if enough resources are dedicated)

1. generate player specific starting fleet from race/game setup file
  1. using predefined ship design
1. use player orders for fleets to generate player turns/movement
  1. Define .x file orders interface
  1. Define orders location in player object (perhaps an orders object) 
1. Update player.m files at end of turn generation 
  * Use [Python 3.4 19.2 JSON](https://docs.python.org/3.4/library/json.html#module-json)?
1. [x] **Design Completed** Player production queue (space object based. do not limit to planet only) data / dictionary?
1. player starting scanning tech
1. add to player turn file - scanned data
1. Basic VC in Template file
  1. .xy file captures the VC used in game
  1. total values and conditions for game
1. Capture Victory Conditions(VC) from game start data and add to game dictionary
1.Player Tech gain by year updates VC condition
1. Generate Player VC resource and planet data from Colonized planet list 
  1. .m files capture the report of VC
  1. each player has dictionary of values 
  1. ‘summary’ dictionary - capturing who has the highest value for each category?
1. Display VC for game from cmd line

1. Generate Custom Player Data Files (.r1)
1. Generate Universe/Game from cmd line using player .r1 data files
1. Place player HW Space Objects
  * Method to modify planet (x,y). 
  * Method to adjust HW locations
  * Any adjustments to (x,y) should be handled smoothly. (fleets are in proper position.)