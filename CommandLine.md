# Purpose
The command line interface allows customization of the game data and generating game files.

# Usage
With Python 3.0+ and in the current working directory (assuming linux OS and other technical dependancies)
> python coreengine.py -h
  * generates the help file



From the Help file:
  -l GAMEFILE           Load .hst file for game. Specify game to load.
                        Generates 1 Year.
  -T GAMETURNS          The number of years to generate after loading a game.
                        Default is 1. Is unnecessary if generating a single
                        game turn
  -n NEWGAME            Enter name for new game. Name must be unique within
                        the same folder. Note: In order to generate a new game
                        this argument is required.
  -g CUSTOMGAME         Generate a new game from a game setup file named:
                        <'game_name'.json>. Enter file name after the '-g'.
                        Without this setting, the game will be generated from
                        the StandardGameTemplate. Use '-c_setup' arg to create
                        this setup file.
  -t TECHTREE           Use a custom tech tree to generate game. FileName
                        should be <tech_tree.tech>. Enter tech filename after
                        "-t". If "OnlyUseCustomTechTree" : "True" key:value is
                        set within the file then the custom file will replace
                        the standard tech tree.
  -r NEWRACE            Enter race name. Name must be unique within the same
                        folder.
  -c_tech CUSTOMTECHTREE
                        Tech tree variations can be loaded by using a seperate
                        <tech_tree.tech> file. Users have three options: 1)
                        Use the command line prompts to add customized tech to
                        the tech file. 2) Indicate the number of new tech
                        items that are desired. A template will be generated
                        in the correct format for the desired number of items.
                        The user can fill in the data from a plain text
                        editor. 3) Existing tech can be modified by including
                        the tech identifier and the dictionary key:value to
                        replace. User must provide the exact standard tech
                        template - tech identifier and the correct dictionary
                        value in order for a change to occur. Changes to
                        standard tech will affect the common tech tree for all
                        players. 4) Existing Tech tree will be saved to file.
                        Set "OnlyUseCustomTechTree" : "True" in the file to
                        replace standard tech tree. No other arguments viable.
  -c_setup CUSTOMSETUP  The custom setup dialog creates an interactive command
                        line session allowing the game host to customize
                        StandardGameTemplate values. The configuration results
                        are saved to an .json file that can be used to
                        generate future games. No other arguments viable.