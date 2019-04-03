# /battleships/
* bin - Store the files after build
* lib - Store dlls
* Resources - Store resources required
* src - Store source codes
* tmp
* build.sh - Compile the program
* clean.sh - Clean the bin folder
* contributors.txt - Name of contributors
* out.txt
* README.md - Notes to user
* run.sh - Run the battleship game

# /battleships/lib
* cygpath
* SwinGame.dll
* SwinGame.dll.mdb
## /battleships/lib/godly
* libSGSDK.dylib
## /battleships/lib/mac
* libSGSDK.dylib
## /battleships/lib/sdl13
* libSGSDK.dylib
## /battleships/lib/win
* jpeg.dll
* libfreetype-6.dll
* libogg-0.dll
* libpng12-0.dll
* libpng13.dll
* libtiff-3.dll
* libvorbis-0.dll
* libvorbisfile-3.dll
* mikmod.dll
* ogg.dll
* SDL.dll
* SDL_gfx.dll
* SDL_image.dll
* SDL_mixer.dll
* SDL_net.dll
* SDL_ttf.dll
* SGSDK.dll
* smpeg.dll
* swingame.rc
* zlib1.dll

# /battleships/Resources
* highscores.txt - High score record
* SwinGame.ico - Swingame icon
* SwinGame.icns
## /battleships/Resources/animations
* splash.txt - Contains splash and explosion animation
* startup.txt - Contains the SwinGame splash screen animation
## /battleships/Resources/bundles
* FileDialog.txt
* splash.txt - Loads all of the resourced used by the splash screen
## /battleships/Resources/fonts
* arial.ttf - Arial font
* cour.ttf - Cour font
* ffaccess.ttf - FF Access font
* maven_pro_regular.ttf - Maven Pro Regular font
## /battleships/Resources/images - contain all the images for the game.
## /battleships/Resources/panels
* FileDialog.txt
## /battleships/Resources/sounds
* error.wav - Error sound
* hit.wav - Hitting ship sound
* horrordrone.mp3 - Background sound
* lose.wav - Lost game sound
* sink.wav - Ship sinking sound
* SwinGameStart.ogg - Swingame start .ogg file
* SwinGameStart.wav - Swingame start .wav file
* watershot.wav - Hit water sound
* winner.wav - Win game sound

# /battleships/src
* DeploymentController.vb - Control the deployment phase.
* DiscoveryController.vb - Handle the battle phase.
* EndingGameController.vb - Handle the end game interactions.
* GameController.vb - Control the whole game.
* GameLogic.vb - Opens the game window, loads resources, runs the game loop, and then frees resources to end the program
* GameResources.vb - Handle the loading of resources needed by the game.
* GameState.vb - State of the game.
* HighScoreController.vb - Control displaying and storing the high score data.
* MenuController.vb - Controls and draws user interface
* UtilityFunctions.vb - Utility and drawing for mouse
## /battleships/src/Model
* AIHardPlayer.vb - Hard difficulty AI Oppenent code
* AIMediummPlayer.vb - Medium difficulty AI Oppenent code
* AIOption.vb - AI option code
* AIPlayer.vb - Code to make AI as a player, can deploy ships and functionality to genereate coordinates and shoot
* AttackResult.vb - Code that give the result of a shot made
* BattleShipsGame.vb - Code that control big part of the game, add players to the game and make sure ships are deployed. Also allow player to shoot and swap turns. Also check if player is destroyed
* Direction.vb - Code to change ship orientation (horizontal/vertical)
* ISeaGrid.vb - Grid interface
* Player.vb - Code for player.
* ResultOfAttack.vb - Code to return the result of attacks.
* SeaGrid.vb - Game sea grid where ships deployed.
* SeaGridAdapter.vb - Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
* Ship.vb - Ship types and attributes. All detail about ship coded here.
* ShipName.vb - Ship names
* Tile.vb - Info on each individual grid tile
* TileView.vb - Contains an enum describing the values that are visible for a given tile

# /battleships/tmp