# ToDo List

## Objective:
Create a ToDo list using Angular.js

## Method:
* Create a list of Items that stores both the text of the ToDo item and whether it has been completed or not
> `$scope.submitNewItem = function (input) {
        $scope.itemList.push(new Item(input));
        $scope.item.item=null;
    };`
> `    $scope.items.forEach(function (item) {
        $scope.itemList.push(new Item(item));
    });
`
* When a new item is submitted, add it to the list, and clear the input field.
> `   $scope.submitNewItem = function (input) {
        $scope.itemList.push(new Item(input));
        $scope.item.item=null;
    };
`
* If an item is completed flip the boolean so that the class can update as well.
> `    $scope.completeItem = function (index) {
        $scope.itemList[index].completed = true;
    };
`
> `<li ng-class="{completed: item.completed}" ng-repeat="item in itemList">`
* When clicking on the trashcan, delete the selected item from the list.
> `    $scope.deleteItem = function (index) {
        $scope.itemList.splice(index,1);
    };
`

***
# Calculator

## Objective:
Create a Calculator using Angular.js

## Method:
* Create an object to track and update the display.
> `$scope.displayObj = {display: ""};`
> `<input ng-model="displayObj.display" id="display" class="col-sm-12 text-right" placeholder="0" disabled>`
* Define a list of operators and their associated functions.
> `    $scope.operators = {
        "+": function (a, b) {
            return a + b
        },
        "-": function (a, b) {
            return a - b
        },
        "*": function (a, b) {
            return a * b
        },
        "/": function (a, b) {
            return a / b
        }
    };
`
* Accept numeric input from number keys and append it to the number displayed.
> `    $scope.clickNumber = function(num){
        if ($scope.displayObj.display in $scope.operators){
            $scope.displayObj.display = "";
        }
        $scope.displayObj.display += num.toString();

    };
`
* Accept operator input and check for previously selected operators to perform math, warn about entering too many operators, or to prepare the next operation.
> `    $scope.clickOp = function(op){

        //proceed with updating the display with the selected operator
        var continueCalc = function(op) {
            $scope.displayObj.display = null;
            $scope.displayObj.display = op;
            $scope.lastOp = op;
        };

        //Update the running total, if there are no operators, store the current display as total
        if ($scope.lastOp===""){
            total = parseFloat($scope.displayObj.display);
            //update the display
            continueCalc(op);
        }else {
            //Disallow entering multiple operators back-to-back
            if ($scope.displayObj.display in $scope.operators) {
                alert("Enter a number before entering another operator.");
            }
            //if there is a lastOp, perform the previously requested operation
            else {
                total = $scope.operators[$scope.lastOp](total, parseFloat($scope.displayObj.display));
                continueCalc(op);
            }
        }

    };
`
* Process the previously requested operation with the running total and the currently displayed number.
> `    $scope.equals = function(){
        $scope.displayObj.display = $scope.operators[$scope.lastOp](total,parseFloat($scope.displayObj.display));
        total = 0;
        $scope.lastOp = "";
    };
`
