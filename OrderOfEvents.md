# Purpose
The Order of Events contains the sequence by which the data in the StarsCoreEngine is processed.

# Called By
* Something other then the Game Object. 
* (Note as of 20150131 the **game.py** file contains **Game()** and other command line methods. The proper command will open a stored **.hst** file - thereby extracting the Game object - and send the Game object to the Order Of Events. )


# Implementation
OrderOfEvents processes the Game object.
> Game should be the primary source connected to all data objects in the game. 
> No data objects should be independent of the Game object. 
    