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
    * Uses the cursor to store the _id of the item if there is only one item in the list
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
* Added Delete button tied to the deleteFromDB function.
* deleteFromDB()
  * Uses the rowID set by the search function when only 1 item is in the list to delete the item matching that _id
### Update employee details
* Added Update button tied to the updateDB function.
* updateDB()
  * Uses the same structure as the save function
  * Updates the row in the database using rowID instead of inserting into the table
### SampleDBContract
* Query to return Employee details joined to Employer details was rewritten to correct ambiguity between the employee._id and the employer._id
  * The provided query created a conflict when referencing the _id column, it returned the contents of the Employer_id instead of the Employee_id as intended.
***
## Firebase
### Welcome Activity
* Directs the user to either the sign-up or sign-in page based on button selection
### Sign up Activity
* Creates a form for user input
* Creates an instance of Firebase
* Presents the user an option to add an image which triggers either a camera intent or a gallery intent
* Using auth, creates a new user using their email and password with a password length check (>= 6 chars)
### Sign in Activity
* Creates a FireBaseAuth instance
* Creates a login form for user input to log in
* The log in attempt checks the email for an @ sign, and the password is checked for length (> 4 chars)
  * Redirects to the Home activity upon success
* Offers buttons to redirect to the Sign up activity or Forgot Password activity if the user needs
### Forgot Password Activity
* Creates a FireBaseAuth instance
* Using auth, sends a password recovery email if it matches the database
### Home Activity
* Gets the Firebase Database instance
  * Loads in previous versions using a datasnapshot
* Creates a form for the user to enter their name and phone number to store in the database
  * If the display text area is empty, creates a new User object and displays the information
  * If the display text area contains information, that database entry is updated with the new information.
*** Firebase add function
### Logout
* Added a button to the Home activity tied to the logout function
