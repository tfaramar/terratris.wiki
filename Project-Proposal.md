# Terratris

## Background


The game of Tetris has been around for more than 35 years. Although many variations have been made, the classic game remains the most popular precisely because of its simplicity. Tetris is played on a rectangular 20 by 10 grid. In gameplay, four-element pieces of seven different geometries, called tetrominoes, fall from the top of the grid sequentially. As each piece is falling, the user can move it laterally across the grid or rotate it around its central axis until it touches the bottom of the grid or a piece that has already been placed on the grid. The player cannot stop the pieces as they are falling, although they can pause the game. The objective of the game is to place the pieces to create as many horizontal lines of blocks across the grid as possible. Once a horizontal line is complete, it will disappear, and any blocks placed on top of it should fall into the empty spaces that it has created. The user will receive points for each successfully completed horizontal line, with bonus points awarded for multiple horizontal lines completed at once. At specific point values, the level of gameplay will increment, and tetrominoes will fall at increasing speeds. The user loses the game when they cannot create horizontal lines quickly enough. When the falling pieces reach the top of the field and block new pieces, the game ends.


## Functionality & MVP


In this version of Tetris, users will be able to:

* Start and pause the game
* Use their keyboard to perform the following actions on falling pieces:
  - Accelerate descension
  - Drop
  - Rotate
* See a preview of the next three pieces
* See their current level
* Toggle music on or off
* See graphic effects when a line is cleared


### This project will also include:

* An About modal describing the rules of the game and showing the keyboard shortcuts
* A production README


## Wireframes

This app will consist of a single screen with the game grid, controls, and links to the Github, my LinkedIn, and the About modal. Game controls will include Start, Pause, and Music on/off buttons. The user will be able to toggle Pause either by clicking on the button or using the “p” button on their keyboard. To one side of the game grid, there will be a small panel showing the shapes of the next three pieces. Below it there will be two icons showing the level at which the user is currently playing, and the number of points they have accumulated.
 
 
## Architecture and Technologies

This project will be implemented with the following technologies:
* JavaScript for game logic
* Anime.js for graphic effects
* CSS for styling
* Webpack to bundle js files

In addition to the entry file, there will be three scripts involved in this project:
board.js: this script will handle the logic for creating and updating the necessary Foo.js elements and rendering them to the DOM.
automata.js: this script will handle the logic behind the scenes. An Automata object will hold a type (hexagon, triangle, or square) and a 2D array of Cells. It will be responsible for doing neighbor checks for each Cell upon iteration and updating the Cell array appropriately.
cell.js: this lightweight script will house the constructor and update functions for the Cell objects. Each Cell will contain a type (hexagon, triangle, or square) and an aliveState (true or false).


## Implementation Timeline

**Day 1**: Setup all necessary libraries, including getting webpack up and running and Anime.js installed. Write a basic entry file and start outlining the scripts. Complete wireframe with desired theme. Goals for the day:
* Successfully bundle entry file
* Setup canvas with game grid
* Start building the seven tetrominoes, with four rotation patterns for each piece


**Day 2**: Connect tetrominoes to grid. Build in the ability to rotate each piece. Goals for the day:
* Complete the tetromino modules (constructor, update functions)
* Implement sequential descent of pieces from top to bottom of grid
* Implement keyboard controls to move pieces laterally and rotate pieces

**Day 3**: Create the tetris logic. Goals for the day:
* Finish writing Tetris game logic:
  - Implement points
  - Implement level up breakpoints, and level-by-level speed increment
* Render level, points, and upcoming pieces in panels to the right of the grid

**Day 4**: Install the controls for the user to interact with the game. Style the frontend, making it polished and professional. Goals for the day:
* Create controls for pause, start, toggle music
* Finish styles
* Build about modal
* Add personal links to page

## Bonus features

My primary goal is to create a clean, well-functioning game of Tetris. However, here are a few bonus features I will focus on once MVP has been reached:

* Implement the awarding of bombs, in singles or pairs, based on the user’s point increases. The bombs can also be moved laterally by the user, and will destroy the first block that they make direct contact with.
* Implement a cooperative two-player option, in which two blocks will fall at a time, and users can use different parts of the keyboard to control each piece.
