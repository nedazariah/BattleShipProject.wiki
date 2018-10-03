### The documentation of source code its findings of the code files in VB format are stated below: 

**1. DeploymentController.vb:** The DeploymentController controls the player's actions like moving during the deployment phase.

**2. DiscoveryController.vb:** Interacting handling input during the discovery phase of the game of actions like attack or handling battle phase.

**3. EndingGameController.vb:** The EndingGameController which is used to handle and manage the interaction at the end of the game.

****4. GameController.vb:**** The role of this class is to control the game by managing the user input and returning the current state in which the game is currently being used.

****5. GameLogic.vb: **** This is the main logic where the game gets instruction on how to execute itself. Like what size to open the graphics window, loading its resources, do while loop on which the game runs until a certain condition is true. For example in the code for GameLogic the game runs until the CurrentState is equal to the GameState.

****6. GameResources.vb: **** On this class the resources of the game are loading like the images, sound effects, music, game fonts, and other methods in the class make use of them to load them corresponding to the game state.

****7. GameState.vb: **** This is an enumerator on which states of the game exist.

****8. HighScoreController.vb: **** This controls what scores will be displayed and rank the high scores accordingly.

****9. MenuController.vb: **** On this module of the game the menu is handled, and user controls from the menus are handled including the main menu, game menu and the setting of the menu.

****10. UtilityFunctions.vb: **** Includes all the utility methods for drawing and interacting with the mouse.






