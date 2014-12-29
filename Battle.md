Describing Battle - as used by Order of Events



* I think the Battle file should be independent from fleets or player objects. (like a separate, self-contained library inside the starscoreengine). 
* When the game Order of Events reaches the battle portion, Battle() will look at each universe at a specific dictionary (called something like: SpaceObjectsAtCoords) and using something like (   l = d.setdefault((25,45), []) ). 
* Each X,Y coord is a possible key to a list of space object ID's present at that location. (Note: need way to use ID to make a decision about the need for a battle)
* If a battle is not necessary, it should continue through the dictionary
* If a battle is necessary:
  * The fleet ID's at the X,Y location will be sent into the Battle object along with game.Player
  * The Battle will generate "Battle Tokens" from the fleets present.
  * The Battle will move (and act) for the tokens according to the Battleboard rules
  * Each "Battle Token" action will be recorded (in sequential order).
  * The results of the battle will change the fleet state 
    * My initial impression is that a "Battle Token" will be associated with the fleet token and perhaps the final state of the Battle Token will result in a fleet token update. 
    * Salvage needs to be computed as a part of this. Perhaps a Salvage object should always be created for each battle and at the end the minerals are in space or on a surface (if orbiting a planet) (assuming the battle recovery rate is identical)
  * The result of the battle may generate a new salvage space object or add minerals to a planet space object 
  * The Battle moves (or log) will be communicated to each player involved