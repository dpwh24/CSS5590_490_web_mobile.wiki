# Android ICP 5
## Purpose
Explain the given source code, and add requested functions.
## SQLLite
### Main Activity
* Creates an activity with two buttons
  * Employer Activity
    * Clicking starts the employer activity
  * Employee Activity
    *Clicking starts the employee activity
### Employer Activity
* Creates an activity with a form to enter Employer details, two buttons, and a RecyclerView
  * Save
    * Stores the values of the form's fields to be used by the SQLLiteHelper to insert them into the database.
      * Queries are helped along by constant values set in the DBContract class
  * Search
    * Takes the values in the form's fields to search the database for similar employers
    * Builds the query using constant values set in the DBContract class in conjunction with the form field values
    * Passes the query to the RecylcerViewCursorAdapter to process the results
### RecyclerViewCursorAdapter
* Processes the database query in the context of a RecyclerView
  * Returned rows are processed into individual list items
### Employee Activity
* Same premise as the employer class except an extra RecyclerView is used to display the employer names that exist in the database
* The second RecyclerView makes use of the JoinRecyclerViewCursorAdapter
### JoinRecyclerViewCursorAdapter
* Same premise as the RecyclerViewCursorAdapter except the query combines the information for both the employee and the employer
***
## SQLLite Add functions
### Delete employee or employer
### Update employee details