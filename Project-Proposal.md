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

This app will consist of a single screen with the game grid, controls, and links to the Github, my LinkedIn, and the About modal. Game controls will include Start, Pause, and Music on/off buttons. The user will be able to toggle Pause either by clicking on the button or using the “p” button on their keyboard. To one side of the game grid, there will be a small panel showing the shapes of the next three pieces. Below it there will be two icons showing the level at which the user is currently playing, and the number of points they have accumulated. A rough mockup can be found [here](https://www.figma.com/file/xLX7eSza7RVbAdI5gbUiRo/Untitled?node-id=0%3A1)

## Architecture and Technologies

This project will be implemented with the following technologies:
* JavaScript for game logic
* Anime.js for graphic effects
* CSS for styling
* Webpack to bundle js files


## Implementation Timeline

**Day 1**: Setup all necessary libraries, including getting webpack up and running and Anime.js installed. Write a basic entry file and start outlining the scripts. Complete wireframe with desired theme. Goals for the day:
- [x] Successfully bundle entry file
- [x] Setup canvas with game grid
- [x] Start building the seven tetrominoes, with four rotation patterns for each piece


**Day 2**: Connect tetrominoes to grid. Build in the ability to rotate each piece. Goals for the day:
- [ ] Complete the tetromino modules (constructor, update functions)
- [x] Implement sequential descent of pieces from top to bottom of grid
- [x] Implement keyboard controls to move pieces laterally and rotate pieces
- [x] Implement function to handle collision with bottom of board, sides of board, and other set pieces
- [ ] Implement function to handle hard drop on spacebar
- [ ] Design file system to hold different parts of game and separate code accordingly

**Day 3**: Create the tetris gameplay logic. Goals for the day:
- [ ] Finish writing Tetris game logic:
  - [ ] Implement points with original Nintendo [scoring system](https://tetris.wiki/Scoring)
  - [ ] Implement level up breakpoints, and level-by-level speed increment
  - [ ] Implement knowledge of player loss, and give signal upon player losing game
- [ ] Render level, points, and upcoming pieces in panels to the right of the grid

**Day 4**: Install the controls for the user to interact with the game. Style the frontend, making it polished and professional. Goals for the day:
- [ ] Import music from MP3 file
- [ ] Create controls for pause, start, toggle music
- [ ] Build CSS Totoro and block components (style for value of 1, per piece)
- [ ] Finish styles
 - [ ] Add animations
- [ ] Build about modal
- [ ] Add personal links to page

## Bonus features

My primary goal is to create a clean, well-functioning game of Tetris. However, here are a few bonus features I will focus on once MVP has been reached:

* Implement the awarding of bombs, in singles or pairs, based on the user’s point increases. The bombs can also be moved laterally by the user, and will destroy the first block that they make direct contact with.
* Implement a cooperative two-player option, in which two blocks will fall at a time, and users can use different parts of the keyboard to control each piece.
* Add another sound option as an alternative to music: [rainforest sounds](http://soundbible.com/1818-Rainforest-Ambience.html)
