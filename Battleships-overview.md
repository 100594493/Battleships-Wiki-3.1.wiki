Welcome to the Battleships-Wiki-3.1 wiki!

# Battleships

## Overview of the game-play
The game ‘Battleships’ will be developed for the PC. It will have a visual style resembling some older arcade games. The audio will be lower quality than today’s average game to keep up with the theme of it being an older arcade game.

## Game screens and flow
![](https://raw.githubusercontent.com/wiki/100594493/Battleships-Wiki-3.1/images/gameflow.png)

## User Interface
* Splash is displays a background image while loading the rest of the same
* Main Menu has a background image and background music playing
 * If the player clicks High scores, a list of the high scores will be displayed with a back button being used to return
 * If the player clicks rules, a set of rules will be displayed with a back button being used to return
 * If the player clicks setup they will be taken a screen where they can choose the location of their ships.

* After the setup, the game begins. Music has changed to something more dramatic and will play sound effects each time someone fires at a grid coordinate (when the user clicks on a tile).

 * Once all ships of a play have been sunk it moves onto the high scores screen. The music has changed back to the same as the menu and the user is prompted to enter their name.

* Once all ships of a play have been sunk it moves onto the high scores screen. The music has changed back to the same as the menu and the user is prompted to enter their name.

## Game-play
* Turn based (Only one player can fire at a time)
* If a player misses, it becomes their opponent’s turn
* If a player misses, the tile they fired upon changes colour
* If the player hit an opponent’s ship, they can fire again
* If a player hits, the tile they fired upon changes colour
* First to sink all their opponent’s ships wins
* When a ship is destroyed, its name is displayed on screen

## Asserts
* Background images are needed for every screen
* The ships require their own images to distinguish them from each other.
* Background music will be needed for every screen.
* Audio clips will be needed for when a player fires, misses or hits.
* A list of rules for the rules screen.