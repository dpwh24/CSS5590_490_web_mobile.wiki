Welcome to the CSS5590_490_web_mobile wiki!
***
The HTML-task was completed in class.
***


### CSS-task part 1
* Change menu icon to notification icon
  * Using the supplied CSS for the menu icon, I copied the code and renamed the id from #menu-icon to #alert-icon and adjusted the background position to -310px on the x-axis to show the notification bell instead.
* Change the Sign In button to a login image.
  * Using the snipping tool, I isolated the icon for one of my google logins and used it as a css background image in a div element.
    * The id #log-icon was used for this element
* Replace the Search Buttons with recently visited pages using flex boxes
  * Using the snipping tool, I isolated the recent pages from a new tab in my browser. I created a large flex container with two smaller flex containers each containing four images.
    * The large container uses the .flex-container class to set the direction to columns, sets the positioning to center, and sets the width to 600px
    * The smaller container uses the .flex-row class to set the direction to rows and the height to 100px
    * The images each use the .flex-item class to set a margin to space out each item
    * Each flex class uses the flex display, and justifies the content to space around.
***
### CSS-task part 2
* Create a Tic-Tac-Toe grid using table elements
  * In a new html document, I created a table with three rows each containing three cells.
    * The cells were giving classes according to their position.
      * Classes:
        * Up: has a 1px solid black bottom border
        * Mid: has a 1px solid black border on the left and right
        * Bottom: has a 1px solid black top border
    * To remove the gaps in the table borders, the padding was set to 0 and the borders were collapsed.
    * The table was centered in the page using a div container with the main-content class.
    * The CSS from part 1 was reused to have the .main-content class available



