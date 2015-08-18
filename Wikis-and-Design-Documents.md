# Game Design Document: Battleships

Welcome to the week3 wiki!

## Team and Title Details

Taylor Grey (4970322)                                        
Conrad Hengstler (100591850)				    
Meng Zhang (2067692)

## Overview of the gameplay

A very short description of the story, target platform, visual style and audio style
Our variation of Battleships is a browser based, casual puzzle/strategy game. Although the selected version of Battleships is limited to the web browser, there is potential for expansions to other platforms as it is a fairly simple game to control and requires small amounts of user input. Its visual style is simplistic and somewhat retro, and it follows the common theme of navy battleships. The audio has no particular style or theme, with only explosions and water splashes being in the game.

## Game screens and flow
Basic screens
![](http://i.imgur.com/COEjHai.png)
When the game start both of the players have 5 different ships, and player will place the ship in random location in the chessboard. All those different ships have 4 different lengths. Aircraft carrier for 5 cells length, battle ship is 4 cells, frigate and submarine take 3 cells and minesweeper is 2 cells.
Introduction screen
![](http://i.imgur.com/s9mZ0Ed.png)
Here is the instruction appear in the start page.
Main menu
![](http://i.imgur.com/EF5fyqT.png)
Main menu is enter name and enter button. Also side button have 3 buttons.
In game 
![](http://i.imgur.com/FyGIv7x.png)
Both players have selected positioning for their ships and have already started firing upon each other. In this case we can only see from one player’s perspective, one of their battle ships has been sunk and they have sunk an opponent’s battleship.
Game target
![](http://i.imgur.com/dUrDsVn.png)
This is the game ship you have.
![](http://i.imgur.com/ouUQEiM.png)
When the ship been damage your chessboard appeal orange cell on your ship and also your ship list get orange mark as well.
Score
![](http://i.imgur.com/OPXAoEl.png)
Score show in the end of the game

## User interface

## Gameplay

A simple game of battleships is played out on an 8 by 8 grid, with 5 different ships between the player and the computer opponent
The game is divided up into two stages, the set-up stage and the battle stage that follows it.

### Set-up Stage:
This stage involves setting up the game board to be ready for battle. The player and computer does this in secrecy from each other.
The player places the five battleships that they have in a spot of their choice on the board, ensuring that all parts of the battleships are within the board space and do not overlap any other ships. The battleships may be rotated in the choosing of their placement.
Once both players are ready, then they can proceed to the next stage, battle.

### Battle Stage:
This stage is where the main game commences. The player has two separate grids laid out in front of them, to the left is your game grid with the 5 ships you can see; to the right is the opponent’s game grid where you can’t see any of their ships.
The player goes first and selects a random square on the enemy’s grid (right grid) that hasn’t been selected yet. The coordinate is passed to the opponent’s game grid and it responds as to whether it was a hit or a miss.
On a hit, you get another turn to select a random square on the enemy’s grid that hasn’t been selected yet.
On a miss then the opponent gets to play their turn. If they hit they get another turn, if they miss then it’s your turn again.

You keep up this turn phase until either the player’s or opponent’s 5 ships are completely destroyed. The victor is whoever has their battleships remaining. 


## Assets

* Battleship selection menu image
* Battleship grid or board image
* 5 length battleship (aircraft carrier)
* 4 length battleship (naval warship)
* 3 length battleship (medium naval warship)
* 3 length battleship (medium naval warship)
* 2 length battleship (small naval warship)
* Captain image
* Captain vocals
* Explosion animation
* Splash animation
* Explosion sound effect
* Splash sound effect
* Text box
* Enter button image
* Title screen image