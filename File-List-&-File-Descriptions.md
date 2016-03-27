### General Overview

All source code for this project is stored in two folders, the src folder and model folder. 

**NB: Model folder is nested inside the src folder**

### src Folder

**DeploymentController:**
Responsible for managing the interactions between the user and the game when he game is in the deployment phase

**DiscoveryController:**
Responsible for managing the interactions between the user and the game when in the battle phase of a game

**EndingGameController:**
Responsible for managing the interactions between the user and the game once a game has ended

**GameController:**
Responsible for controlling the game, managing the input from the user and displaying the current STATE of the game. The State of the game is based off the states listed in GameState

**GameLogic:**
Contains Main method, Entry point for the code on launch, Opens a game window, loads resources and begins game until user sends a request to quit. Handles release of resources and stopping of running services

**GameState:**
File is used to control what is displayed to the user depending on what state the game may be in. Game has several states: 
•	ViewingMainMenu: The player is viewing the main menu.
•	ViewingGameMenu The player is viewing the game menu
•	ViewingHighScores The player is looking at the high scores
•	AlteringSettings The player is altering the game settings
•	Deploying Players are deploying their ships
•	Discovering Players are attempting to locate each others ships
•	EndingGame One player has won, showing the victory screen
•	Quitting The player has quit. Show ending credits and terminate the game

**HighScoreController:**
Controls the collection and displaying of players high scores

**MenuController:**
File controls the drawing of and user interaction with the menus inside the game. Includes, Main Menu, Game Menu & Settings menu 

**UtilityFunctions:**
This file includes methods that allow for drawing and interacting of the users mouse when inside the game


### Model Folder:
**AllHardPlayer**
This is a TYPE of AI player. The HARD player type is the hardest of AI settings. This AI understands the directions of ships and if it hits 2 consecutive ship tiles it will keep shooting to destroy ship. If ship is not destroyed, AI will shoot in opposite direction. If ship is still not destroyed AI understands it has hit 2 ships and will shoot all surrounding tiles until battleships are sunk. Is able to randomly deploy ships and generate coordinates to shoot at target.

**AllMediumPlayer**
This is a TYPE of AI Player. Medium player will aim to destroy a ship if it hits a ship. Does not understand multiple ships. Once a ship has been found it will target that same ship until destroyed. Is able to randomly deploy ships and generate coordinates to shoot at target

**AIOption**
File contains enumerations for different levels of AI. Easy, Medium & Hard

**AIPlayer**
This File is a type of player. Able to randomly deploy ships and also generate random coordinates to fire at tiles

**AttackResult**
AttackResult File returns the outcome of a fired shot. E.g. Hit/miss an enemy battleship

**BattleShipsGame:**
This file controls a major part of the game, including configuration and whilst the game is running. Adds two players to the game and ensures that both players have deployed all of their ships before starting the game. Allows players to shoot and swap turns between players. Checks to see if players are destroyed. 

**Direction:**
Provies enumerations for the direction ships can be oriented when setting up the game. Options are:
•	LeftRight: Ship can be oriented left/right
•	UpDown: Ship can be oriented up/down

**ISeaGrid:**
Allows for each player to see and attacked their opponents grid. This file is the read only interface of the opposing player’s grid.

**Player:**
File controls the players grid and provides ability to view enemy grid. File will check if all ships are deployed and if all ships are destroyed. 

**ResultofAttack:**
Enumeration for the different results from a players attack. Types are:
•	Hit: Player Hit Something
•	Miss: The player missed something
•	Destroyed: Ship Destroyed
•	ShotAlready: Location already shot at
•	GameOver: Player has destroyed all enemy ships

**SeaGrid:**
Provides the grid in which a player deploys their ship onto. This grid is viewbale via ISeaGrid interface as a read only grid

**SeaGridAdapter:**
Changes the view of a grid so that if a ship is presented it changes the view into a sea tile as opposed to a ship tile

**Ship:**
Holds the details about a ship itself including;
•	Name
•	Size
•	Number of Shots Taken
•	Location
•	State (Deployed, Destroyed)

**ShipName:**
A enumeration for all the different types of ships in the game. Holds the name along side the amount of hits it can take.
•	None: 0
•	Tug: 1
•	Submarine: 2
•	Destroyer: 3
•	Battleship: 4
•	AircarftCarrier: 5

**Tile:**
Holds date for each tile on the grid. A tile knows its loation on the grid, if a ship is on it and if t has been shot.

**TileView:**
This is an enumeration file that hold the state for any given tile so that a player can visually understand the state of a tile
•	Sea: The player can see the Sea
•	Miss: The viewer knows the site was attacked but nothing hit
•	Ship: Viewer knows there is a ship at this tile
•	Hit: Viewer knows that the tile was attacked something was hit


