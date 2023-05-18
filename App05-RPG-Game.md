``## App05
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.

### The app can be developed using C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox. This video [The Best Games Made with MonoGame](https://www.youtube.com/watch?v=0S8pixXWqD0&ab_channel=AskGamedev) is a good introduction to the history of MonoGame.



## Take a copy of this wiki page and come back from Easter with a selected game outline including a general description of the game and a list of specific features that match the original user requirements.


## [App05 MonoGame Template created by Derek and Andrei by clicking on the Use this Template Button](https://github.com/BNU-CO453/App05MonoGame) or
## [App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)
## [Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)

* ## Game description:
### This game is a third person flying game, and the goal is to avoid hitting the walls when flying the helicopter. 

## ![image](https://github.com/MeEntity/Applications-Programming/assets/114832186/77521ef3-3034-4e6f-8d29-40ee88a144f8)# 


### Basic Features:
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects and music
12. The game demonstrates outstanding game play


# Game Analysis & Design
## Game Use Case Diagram
### This must include all the proposed features, your tutor must mark it in week 11 before coding starts

Use Case Descriptions
This must be created before coding starts and you tutor should mark it before you start coding in week 11

## Game Class Diagram
Game Class and Controllers: This must be reverse engineered after coding is completed



## Game Class Diagram
Sprites Inheritance: This must be reverse engineered after coding is completed

# Game Testing

## Start of the game.
There is a 3 second countdown before the game starts:

## ![image](https://github.com/MeEntity/Applications-Programming/assets/114832186/b7dbd45d-803e-4c17-95fb-ef650805c5f4)

## Middle of the game.

After the countdown, the game starts, the player can fly the helicopter in a way to avoid impact with the walls. 
![image](https://github.com/MeEntity/Applications-Programming/assets/114832186/5e0c0e14-3d80-4693-b453-91f20085f92c)

The game uses collision detection to detect when the helicopter collides with the walls.

## Losing of the game.
When the player collides with a wall, the game will end, and the player will be prompted to restart.

![image](https://github.com/MeEntity/Applications-Programming/assets/114832186/a64a2057-ffa7-462a-a15b-0bdf316038d7)

## Features:
![image](https://github.com/MeEntity/Applications-Programming/assets/114832186/9c436eec-e5e9-4e8d-89df-4f311fdd30d4)

The progress that the player makes while playing the game will be kept and stored in the user's computer. This means the high scores will be different for each player.

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*

1. Improvement - Could make a mobile version of the app.
2. Extension - Could add more opposing characters which will prevent the player from achieving the goal
3. Improvement - Could add more helicopter animations
4. Improvement - Added countdown and game over screens
5. Extension - Could have added more projectiles 




