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
## YouTube Search
### Creating the Text Box and Button
HTML components are created using bootstrap flex containers for responsiveness. Angular app, module, and controller tags extend functionality and allow event-driven functions.

```html
<!-- Set a container to act as the top search bar, and hero shot -->
    <div id="logo" class="logo">
        <div class="row justify-content-center">
            <div class="d-flex">
                <div class="row justify-content-center" style="height: 100px;">
                    <!-- When using the YouTube logo, one must be careful not to distort the image -->
                    <img class="d-flex" src="images/yt_logo_rgb_light.png" style="height: 100%; width: auto;"/>
                </div>
            </div>
        </div>
        <div class="row justify-content-center">
            <div class="d-flex mt-3">
                <div class="row justify-content-center">
                    <div id="buttons" class="md-form">
                        <label for="searchBar">
                            <i class="fa fa-search" aria-hidden="true"></i>
                        </label>
                        <!-- Set the input equal to the angular object query to process the search -->
                        <input  id="searchBar" ng-model="query" value='cats' type="text"/>
                        <!-- On click, start the search function to return the top 20 matches -->
                        <button id="search-button" ng-click="search()">Search</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
```
When the page loads, the YouTube logo and the search input are displayed in the center of the page.
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/search_bar.png)

### Logic for Dynamic Creation of List
The next block of code dynamically displays results from the `search()` function.
```html
<div class="row" id="search-container" >
    <!-- Using the items found in search result, create an equal number of this section -->
    <div class="border view overlay zoom z-depth-5 rounded m-3" ng-repeat="item in searchResult">
        <div class="row">
            <div class="col-sm-12 m-3">
                <!-- Call the setVideo function with the videoID and title to be displayed in the modal -->
                <div class="media"  ng-click="setVideo(item.id.videoId,item.snippet.title)">
                    <!-- Pull the thumbnail from the JSON and display it -->
                    <img class="d-flex mr-3" src="{{item.snippet.thumbnails.medium.url}}" />
                    <div class="media-body mr-3">
                        <h5 class="mt-0 font-weight-bold">{{item.snippet.title}}</h5>
                        {{item.snippet.description}}
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
```
When the user clicks the search button, the JSON objects in the response populate the `search-container` with a thumbnail, title, and description.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/search_results.png)


### Modal Player 
Each item in the `search-container` acts as a button. When clicked, this launches a modal which pops up to play the selected video.
```html
  <!-- Modal -->
    <!-- Pops up when an item is clicked and plays the selected YouTube video -->
    <div class="modal fade" id="videoModal" tabindex="-1" role="dialog" aria-labelledby="videoModalLabel"
         aria-hidden="true">
        <div class="modal-dialog" role="document">
            <div class="modal-content">
                <div class="modal-header">
                    <!-- Get the video title from the controller to use as the modal-title -->
                    <h5 class="modal-title" id="videoModalLabel">{{title}}</h5>
                    <button type="button" ng-click="closeModal()" class="close" data-dismiss="modal" aria-label="Close">
                        <span aria-hidden="true">&times;</span>
                    </button>
                </div>
                <!-- The YouTube iframe is altered using jQuery -->
                <div class="modal-body">
                    <iframe id="YouTubeVideo" width="100%" height="315" frameborder="0" allowfullscreen></iframe>
                </div>
            </div>
        </div>
    </div>
```
The modal pops up in front of the list, which fades while the modal is open. When the modal is closed, the video stops playing.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Documentation/Images/modal_player.png)

### Angular Http request logic
In the `search.js` file, the search function handles the click event, creates an http request, and stores the resulting JSON objects. The `ng-repeat` in the search container uses the JSON results to create the displayed list of YouTube videos. This application uses an API key and returns the top 20 results. By using an API key, the user does not need to use a Google sign-in to search the YouTube API.
```js
$scope.search = function () {
            console.log("search clicked");
            let q = $scope.query; //get the search term from the input field
            if (q != null && q !== "") { //check if there is input in the field to search
                let handler = $http.get(url + "search?" +  //build the API call
                    "part=" + "snippet" +
                    "&q=" + $scope.query +
                    "&type=" + "" +
                    "&key=" + apiKey +
                    "&maxResults=" + "20");
                handler.success(function (response) { //if the call was successful
                    $scope.transit(); //remove the hero shot elements to move the logo and search to the top of the page
                    console.log(response);
                    $scope.searchResult = response.items; //store the items section of the returned JSON for ng-repeat
                });
                handler.error(function (response) {
                    alert("There was some error processing your request.")
                });
            }
        };
```
## Discussion
This project created opportunities to implement a variety of web technologies in a real-world style application. The skills, tools, and coding practices used in this project are high-leverage fundamentals for professional web developers.
## Conclusion
This project was engaging, the problem was aligned to professional demands, and the challenge to incorporate a range of technologies made the task rigorous.