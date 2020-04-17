# Main Game Files
#### DeploymentController.vb
- Manages player input and produce corresponding actions during deployment phase
- Draws deployment screen and shows current state
#### DiscoveryController.vb
- Handles player input during discovery phase and manage actions in battle phase
- Draws game screen for attack phase
#### EndingGameController.vb
- Manages and draws game ending screen and shows game result
- Allows user to read high scores
#### GameController.vb
- Controls the interaction between gameplay and user input and displays current state of the game
- Manage gameplay settings, game resources and game actions
#### GameLogic.vb
- Draws game window and manage game resources
#### GameResources.vb
- Manipulate assets such as fonts, images, sound, text and animation
#### GameState.vb
- Returns current game state
#### HighScoreController.vb
- Display and manages user input and high scores
- Sort high scores and read/write into text file
#### MenuController.vb
- Display and handles menu interactions
- Process user input and display corresponding state, screen and action
#### UtilityFunctions.vb
- Manages mouse methods and drawings such as game screen, objects, and animation 



# Model
The model files are located inside **src** folder

* AIHardPlayer.vb

_Description:_ AIHardPlayer is a type of player. This AI will know directions of ships. When it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If the Ship is not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

* AIMediumPlayer.vb

_Description:_ The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship. Similar to AI hard player but this AI is not as "smart" as AI hard player.

* AIOption.vb

_Description:_ enumeration for different AI levels.

* AIPlayer.vb

_Description:_ The AIPlayer is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles. AI player is not as "smart" as AI medium player.

* AttackResult.vb

_Description:_ AttackResult gives the result after a shot has been made.

* BattleShipsGame.vb

_Description:_ The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

* Direction.vb

_Description:_ The direction the ship can be oriented. enumeration for the direction.

* ISeaGrid.vb

_Description:_ The ISeaGrid defines the read-only interface of a Grid. This allows each player to see and attack their opponent's grid.

* Player.vb

_Description:_ Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

* ResultOfAttack.vb

_Description:_ The result of an attack.

* SeaGrid.vb

_Description:_ The SeaGrid is the grid upon which the ships are deployed.

* SeaGridAdapter.vb

_Description:_ The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

* Ship.vb

_Description:_ A Ship has all the details about itself. For example the ship name, size, number of hits taken and the location. It is able to add tiles remove hits taken and if it's deployed and destroyed.

* ShipName.vb

_Description:_ The names of all of the ships in the game

* Tile.vb

_Description:_ Tile knows its location on the grid, if it is a ship and if it has been shot before

* TileView.vb

_Description:_ The values that are visible for a given tile.

* MenuController.vb

_Description:_ The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, the game menu and the settings menu.


