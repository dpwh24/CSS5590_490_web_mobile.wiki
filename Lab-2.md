# Lab 2
## Introduction
The two modules presented, Tic-Tac-Toe and YouTube search, make use of Angular.JS to achieve dynamic pages that are responsive to user interaction.
***
## Tic-Tac-Toe
### Creating the game tiles
Each individual clickable element that makes up the game is composed of a `Tile` object.
```js
function Tile() {
    this.state = " ";
    this.set = false;
}
```
The `.state` of the object is to track the player indicator `$scope.player = ["X","O","♠","☺","♪"];` and the `.set` of the object is to prevent the object from being altered after it has already been select.

### Logic for dynamic grid creation
To facilitate a tic-tac-toe game that can exist with more than 3 rows and columns, a nested array was required. Since the size of the grid is not known, there was no practical way to achieve this without needlessly creating arrays and complicated if statements. Instead, each `Tile` object created to build the game interface is stored into a `TileList` object.
```js
function TileRow(list){
    this.list = list;
}
```
Once a `gridSize` number of `Tile`s have been inserted into a `TileList`, the entire `TileList` is added to an array. This array is then used to build the game field using `ng-repeat` elements in a table. The `rows` variable is an array of `TileList`s, and each `row.list` is a `TileList`.
```html
<table align="center">
    <!-- rows contains the grid size number of tileList objects -->
    <tr ng-repeat="row in rows">
        <!-- row.list is a tileList object that contains a list of tiles to fill the game grid -->
        <td ng-repeat="tile in row.list" ng-click="changeState(tile)">
            <button class="btn-default btn btn-block justify-content-center"
              style="min-width:85px; min-height: 60px;font-size: 20px;">
                {{tile.state}}
            </button>
        </td>
    </tr>
</table>
```
### Playing the game
Upon loading the page, the player is presented the standard 3x3 grid for 2 players.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/tictactoe_start.PNG)

Inputs are included to adjust the grid size from 3-9, and the number of players from 2-5. Clicking New Game will start a new game with those settings by clearing the old field and building a new one.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/tictactoe_play.PNG)

Players will continue selecting buttons until a player wins or there are no moves available. As the turn changes, the turn indicator also changes color.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/tictactoe_end.PNG)
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/tictactoe_tie.PNG)

### Styling
Style elements are adopted from the MDB bootstrap library. These are used, primarily, for the built in animations. Each button has a mild effect when pressed, the turn indicator flips into view upon the game start and falls off the page at the game end, and the end game notification will slide into view at the appropriate time. This library also helps move the font-awesome icons inside the input fields.

### Game logic
When a game grid `Tile` is selected, the icon associated with that player is selected from `$scope.player = ["X","O","♠","☺","♪"];`, is written to the object, and is displayed inside the button via `{{tile.state}}`. This also changes `Tile.set` to prevent the button from being selected a second time during the game.

After each selection, the `rows` array containing the `TileList`s is evaluated for win conditions. The win condition is getting `gridSize` buttons in a row, column, or diagonal. This is done by building the complete string for each row and counting if the number of characters present in the first position matches the `gridSize`. Each complete row string is then converted into a column string and two opposing diagonal strings to check the same.

If the characters match `gridSize` or there are no available moves left, the win/endGame condition is set which updates the display.
***
