# Lab 3
## Objectives
Use D3 to visualize data gathered from an API call, and create a mobile application where users can sign up, login, and login with social media.
***
## D3
### Plan
Since there was concern about obtaining a Twitter API key in a reasonable timeframe, the YouTube API was explored again. Here, a user is searched and their subscription list is visualized as circles and sized according to the number of videos associated with that channel.

### Layout
In an effort to reuse code, the layout for [Lab2 - YouTube](https://github.com/Viral1101/CSS5590_490_web_mobile/tree/master/Lab2/YouTube) was adopted. The main screen presents a hero shot of the YouTube logo, search bar, and a brief description of what will happen.
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Lab3/Documentation/main.PNG)

Searching a user name that has a public subscription list will return their list visualized as circles.
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Lab3/Documentation/search1.PNG)

When mousing over the circles, a tooltip appears to identify the channel and display the number of videos.
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Lab3/Documentation/tooltip.PNG)

Search a user name that has a private subscription list will result in an error message, and the page is restored to the original hero shot.
![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/Lab3/Documentation/error.PNG)

### Getting the Data
When a user name is entered into the search bar and the search button is clicked, an API call is initiated to get the channel ID. Other channel details are stored for display later in case the channel does not have a public subscription list.

```js
        $scope.search = function () {
            console.log("search clicked");
            let q = $scope.query; //get the search term from the input field
            if (q != null && q !== "") { //check if there is input in the field to search

                //API call to get the channelID from the user name
                let handler = $http.get(getChannelURL +
                    "&forUsername=" + $scope.query +
                    "&key=" + apiKey);
                handler.success(function (response) { //if the call was successful

                    //get the channel details from the JSON to set later so that the page
                    // isn't distorted by updating it too soon
                    var channelTitle = response.items["0"].snippet.title;
                    var channelID = response.items["0"].id;
                    var thumbnail = response.items["0"].snippet.thumbnails.medium.url;
                    var description = response.items["0"].snippet.description;
```

After getting the channel ID, a sub API call can be generated to get the subscription list of the user. That information is then sent on to the D3 bubbles function for visualization. Even if an error is returned, the json is sent on to the bubbles D3 function to clear the canvas.

```js
 //Define a sub api call to get the subscription list of the channel by using the id
                    // obtained in the previous API call
                    let subsHandler = $http.get(subsURL +
                        "&channelId=" + channelID +
                        "&key=" + apiKey +
                        "&maxResults=" + 50);
                    subsHandler.success(function (response) { //if the call was successful
                        $scope.transit(); //move the logo and search bar out of the way
                        $scope.channelTitle = channelTitle; //
                        $scope.thumbnail = thumbnail;       //set the channel variables to display in the media object
                        $scope.description = description;   //
                        $scope.bubbles(response);           //**call the d3 function to create the bubble svg
                        console.log(response.kind);
                    });
                    //Some channels do not permit seeing their subscription list, so the page needs to be reset
                    subsHandler.error(function (response) {
                        $scope.channelTitle = "";   //
                        $scope.thumbnail = "";      //clear channel variables
                        $scope.description = "";    //
                        $scope.transitBack();       //put the logo back in the middle
                        $scope.bubbles(response);   //remove the bubble svg
                        alert(response.error.message)
                    });
```
### Visualizing the Data
Everytime the bubbles function is called, any previous visualizations are deleted and if the json is the result of an error, the function will terminate.
```js
            d3.selectAll("svg").remove();   //clear out any previous graph
            d3.selectAll("div.tooltip").remove();   //remove previous tooltip div
            if(json.error) return;          //end the function if in an error condition
```

An svg object is created and attached at a specific point in the HTML designated by the #graph id. A bubble object is then packed with functions to help create it. Each bubble, then, has a node attached which processes the information contained within the JSON to generate the size and position of the bubble.
```js
            var diameter = 600;

            //create the svg object and add the <svg> tag to the page
            var svg = d3.select('#graph').append('svg')
                .attr('width', diameter)
                .attr('height', diameter);

            //load the information
            var bubble = d3.layout.pack()
                .size([diameter, diameter])
                .value(function (d) {
                    return d.size;
                })
                .sort(function (a, b) {
                    return -(a.value - b.value)
                })
                .padding(3);

            // generate data with calculated layout values
            var nodes = bubble.nodes(processData(json))
                .filter(function (d) {
                    return !d.children;
                }); // filter out the outer bubble
```

The visualization object is declared to encompass all circles contained within the svg object, and a div needs to be defined to serve as a tooltip to display the channel information.
```js
            var vis = svg.selectAll('circle')
                .data(nodes);

            //create the div object to relocate when the bubbles are moused over/out
            var div = d3.select("body").append("div")
                .attr("class", "tooltip")
                .style("opacity", 0);
```

The visualization object has a circle tag appended to it with dimensions defined previously. To make the graph more interesting to look at, each circle is colored at random. To facilitate the tooltip, mouseover and mouseout functions are defined to move the tooltip div to the moused over circle and fade it out when the mouse leaves.
```js
            vis.enter().append('circle')
                .attr('transform', function (d) {
                    return 'translate(' + d.x + ',' + d.y + ')';
                })
                .attr('r', function (d) {
                    return d.r;
                })
                .attr('class', function (d) {
                    return d.className;
                })
                .style("fill",function() {
                    return "hsl(" + Math.random() * 360 + ",100%,50%)"; //random color generator
                })
                .on("mouseover", function(d) {          //move the tooltip div and set the values when mousing over a bubble
                    div.transition()
                        .duration(200)
                        .style("opacity", .9);
                    div	.html(d.name + "<br/>"  + d.size)
                        .style("left", (d3.event.pageX) + "px")
                        .style("top", (d3.event.pageY - 28) + "px");
                })
                .on("mouseout", function(d) {           //hide the tooltip on mouseout
                    div.transition()
                        .duration(500)
                        .style("opacity", 0);
                });
```

To create the circles, the JSON needs to be parsed. The names and size are of the most interest, the size because the circle radius is based on that.
```js
            function processData(data) {
                var obj = data;

                var newDataSet = [];

                //create an empty object if an error state gets through
                if(data.error) return {children: newDataSet.push({name: "", className: "", size: 0})};

                //Gather the channel titles and the number of videos they have
                var titles = obj.items.map(function(d) {return d.snippet.title});
                var counts = obj.items.map(function(d) {return d.contentDetails.totalItemCount});

                //build the object to store and access later
                for (var i=0; i< titles.length; i++) {
                    newDataSet.push({
                        name: titles[i],
                        className: titles[i].toLowerCase(),
                        size: counts[i]
                    });
                }
                return {children: newDataSet};
```
### HTML
The dynamic information is contained within a media div. The channel thumbnail is displayed with the channel name (which may be different from the user name) and channel description. Also in that media object, the svg will be appended in the #graph <section>.
```html
 <div class="">
        <div class="row justify-content-center">
            <div class="media">
                <!-- Pull the thumbnail from the JSON and display it -->
                <img class="d-flex mr-3" src="{{thumbnail}}"/>
                <div class="media-body mr-3">
                    <!-- Get the channel title and channel description from the JSON item and display them inside a media object -->
                    <h5 class="mt-0 font-weight-bold">{{channelTitle}}</h5>
                    {{description}}
                    <!-- holder for the d3 graph -->
                    <section id="graph"></section>
                </div>
            </div>
            <h1></h1>
        </div>
    </div>
```
### References
* [Lab2 - YouTube](https://github.com/Viral1101/CSS5590_490_web_mobile/tree/master/Lab2/YouTube)
* [Tomomi Imura (@girlie_mac) - Bubble Chart with D3](https://codepen.io/girliemac/pen/cDfmb)
* [Déborah Mesquita - Reusable bubble chart](https://bl.ocks.org/dmesquita/37d8efdb3d854db8469af4679b8f984a)

***
## Social Login
### Plan
While each platform is unique, the general procedures for implementing social login are similar.
1. Set up repositories specific to the social platform.
2. Register on the social platform as a developer and register the app in development.
3. Add the SDK to the app manifest.
4. Add the appropriate button from the SDK.
5. Add appropriate code to initialize the SDK and handle the button being clicked.

### Layout
For the login activity, a constraint layout was used to display the multiple login buttons:


![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/490_Mobile_Lab3/screencaptures/loginactivity.PNG)

After login, the user is redirected to an activity that displays user profile details. This activity uses a relative layout, as well as scroll view to allow for possible expansion of types of profile data that may be displayed:

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/490_Mobile_Lab3/screencaptures/profiledetails.PNG)


### Implementing the Social Login

In order to utilize the social login functions, a number of libraries must be imported, as needed, for each social media platform:

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/490_Mobile_Lab3/screencaptures/socialimports.PNG)


Each login button has different parameters for implementation, but each is instantiated from the appropriate SDK in similar fashion. Facebook uses a `registerCallback` method, Google uses `setOnClickListener`, and Twitter needs `setCallback`.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/490_Mobile_Lab3/screencaptures/social%20buttons.PNG)
      

Upon login success, an `Intent` is used to send the user to the aforementioned `profile details` screen.

![](https://github.com/Viral1101/CSS5590_490_web_mobile/blob/master/490_Mobile_Lab3/screencaptures/handleresult.PNG)

