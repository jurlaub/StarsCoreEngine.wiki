# Purpose
This page should capture the thoughts related to transferring game data between the StarsCoreEngine and a client.

# Objectives
* Use JSON 
* Player data is separate - each player has a file for their turn. This should only contain data which the player could know based on their intel capabilities. (i.e. A player could not "view" their .m file to 'cheat') 
* Restricting player data from the game 'host' is not necessarily an objective of the StarsCoreEngine


# Data
## .m file => From StarsCoreEngine to Client
* The universe state ('as known by the player') should be communicated to the client
  * All information contained in the player object
  * The player object has an "Intel" dictionary/object that contains scanned and detected (i.e. through battle) information that is knowable to the player. 
    * Planets, Fleets, Other Space Objects should have a function that can return Normal and Pen scan information about the respective object that will be incorporated into the Intel file. 
    * Messages would be included in the Player object
    * Player log information would also be included in the player object.
* Battles
  * All information about a battle should be one entry under the "Battle" key
  * The player fleets involved (with information: ship design, etc.) should be captured
  * Battle Object should define 'ship stack token names' separate from the players fleet
  * The Battle object can then record the battle state by round for each object.

## .x file => from Client to StarsCoreEngine
* The .x file should only contain orders and any in-game messages.
* While the user will generate game actions somewhat arbitrarily, the game needs to generate the activities according to the Order of Events. 
  * I think this means that each player action must be ordered - sequentially. 
  * and roughly grouped according to the Order of Events.
  * So if a user Waypoint 0 loads 50kt colonist to FleetID ###, does a bunch of other activities, and then changes the number of colonists to 25kt loaded -> When the game generates, it will first load 50kt, then change to 25kt colonists. 
  