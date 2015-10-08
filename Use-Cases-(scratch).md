# Inventory

UCI1||
|---|---|
Use case name:| Remove, edit, or add item to inventory
Actors:| Owner
Brief Description:| Allows owner to remove, edit, or add a service to their inventory
Triggering event:| The owner wants to remove, edit, or add a service to their inventory
Precondition:| Server must be available
Postcondition:| System must display updated inventory
Input:| Owner selects to remove, edit, or add an item to inventory
Output:| The system displays the inventory
Normal Execution Path|1. Actor opens application
||2. System loads the inventory
||3. System displays inventory to the screen
||4. UCI3
||5. UCI4, UCI5, or UCI6
Exception Path:| 2. Server is down (System displays "Can't connect to server")
Test Description:| Tests visibility of listview of inventory
|| Tests adding, editing, and deleting service to listview in UI
Test Source:| 

UCI2||
|---|---|
Use case name:| View inventory
Actors:| Owner
Brief description:| Allows owner to view their current inventory and its details
Triggering event:| The owner wants to view their inventory and its details
Precondition:| Server must be available
Postcondition:| System must display inventory
Input:| Owner tells the system they want to view their inventory
Output:| Inventory from device memory is loaded on to the screen
Normal Execution Path|1. Owner tells the system they want to view their inventory
||2. System loads the inventory
||3. System displays the inventory on the screen
Exception Path:| Server is down (System displays "Can't connect to server")
Test Description:| Tests visibility of listview of inventory
Test source:|

UCI3||
|---|---|
Use case name:| View inventory items
Actors:| Owner
Brief description:| Allows owners to view items in their inventory
Triggering event:| The owner wants to view each of their inventory items
Precondition:|
Postcondition:|
Input:| Owner selects to view inventory service
Output:| The system displays the service
Normal Execution Path|1. Owner invokes UCI1 or UCI2
||2. Owner tells the system they want to view an item
||3. System displays the item on the screen
Exception Path:| 
Test|

UCI4||
|---|---|
Use case name:| Choose if shareable
Actors:| Owner
Triggering event:| Actor wants to choose if an item is shareable
Brief description:| Allows user to set an item in their inventor to shareable
Input:| Owner selects if a service is shareable
Output:| The system makes the service shareable
Normal Execution Path|1. UCI3
||2. Owner tells the system if an item is shareable
||3. System updates if a service is shareable or not 
||4. System displays the updated service
Exception Path:|
Test|

UCI5||
|---|---|
Use case name:| Edit or modify inventory items
Actors:| Owner
Triggering event:| Actor wants to edit or modify an item
Brief description:| Allows actor to edit or modify an inventory item
Precondition:| Owner must have an inventory with items to edit
Postcondition:| System updates item and displays it to user
Normal Execution Path|1. UC1 or UC2
||2. Owner tells the system they want to edit a specific item
||3. Owner edits the item
||4. System updates the item in memory
||5. System displays the item on screen
Exception Path:|
Test|

UCI6||
|---|---|
Use case name:| Delete inventory
Actors:| Owner
Brief description:| Allows actor to delete an inventory item
Triggering event:| Actor wants to delete an inventory item
Precondition:| Owner tells the system to delete an item
Postcondition:| System deletes item and shows updated inventory list to user
Normal Execution Path|1. UC1 or UC2
||2. Owner tells the system to delete an item
||3. System deletes the item from the inventory
||4. System display updated inventory
Exception Path:|
Test|

#Friends
UCF1  ||
|---|---|
Use case name:|Add Friend
Actors:| User
Goal:| User adds a friend to their friend list 
Trigger:| User chooses the add friend option
Precondition:| User knows the textual username of the friend they want to add.
Postcondition:| On success friend is added to User's friend list
Basic Flow|1. User Navigates to the friends activity/menu/w/e
||2. User selects "Add friend" button
||3. System asks user to input the username of the friend they would like to add to their friend list
||4. User enters the username of the friend(user) they wish to add to their friend list 
||5. System verifies that the entered username exists
||6. System verifies that the entered username is not already in the user's friend list
||7. System adds the entered username into the user's friend list
||8. System notifies the user of the successful add  
Exceptions|5. The entered username does not exist
||5.1 System displays an error
||5.2 System returns to step 3
||6. The entered username is already in the User's friend list.
||6.1 System displays an error
||6.2 System returns to step 3
Qualities:| System responds in under 5 seconds for adding a username to a user's friends list
Constraints:| Use list/database of existing Users
Includes:|
Extends:|
Related Artifacts:| US02.01.01, US02.02.01
Notes:| Perhaps we should add the ability to add a friend directly from a User's profile.
Open Issues:|

UCF2  ||
|---|---|
Use case name:|Remove Friend
Actors:| User
Goal:| User removes a friend from their friend list 
Trigger:| User chooses the remove friend option
Precondition:| User has at least one friend in their friend list
Postcondition:| On success friend is removed from User's friend list
Basic Flow|1. User Navigates to the friend list activity/menu/w/e
||2. User selects the friend they wish to remove
||3. System displays a friend menu
||4. User selects remove friend option from menu
||5. System prompts user to confirm removal
||6. User confirms
||7. System removes selected friend from User's friend list
||8. System notifies the User of a successful removal
Exceptions:|
Qualities:| System responds in under 5 seconds for removing a friend from  a User's friend list
Constraints:| Use a list/database of existing Users
Includes:|
Extends:|
Related Artifacts:| US02.03.01
Notes:| Perhaps we should add the ability to remove a friend directly from a User's profile.
Open Issues:|

UCF3  ||
|---|---|
Use case name:| Create new User account
Actors:| User
Goal:| Create a new User in the application database
Trigger:|User selects the Sign upp button from the main screen
Precondition:|The User wants to create an account for the application and knows what username they would like to have
Postcondition:|A new User account is created
Basic Flow|1. User selects the Sign up button from the main screen 
||2. System prompts User to enter an email address and username
||3. User enters their email address and username
||4. System verifies that the entered email is a real email
||5. System verifies that the entered email is not already in use in the system
||6. System verifies that the entered username is not already in use in the system
||7. System asks User for additional information (Contact information, City, ...)
||8. User enters their information
||9. System stores the user information 
Exceptions|4. Email is not real/incorrectly formatted
||4.1 System displays an error
||4.2 System returns to step 2
||5. Email is already in use in the system
||5.1 System displays an error
||5.2 System returns to step 2
||6. Username is already in use
||6.1 System displays an error
||6.2 System returns to step 2
Qualities:|System stores and creates a new user in under 5 seconds
Constraints:| Use database of existing Users
Includes:|
Extends:|
Related Artifacts:|US02.04.01
Notes:|
Open Issues:|

UCF4  ||
|---|---|
Use case name:| View Profile
Actors:| User(1), User(2) 
Goal:| View the profile of known User
Trigger:| User selects the Username of another User
Precondition:| User is presented with the Username of another User
Postcondition:| Profile of other User is displayed
Basic Flow|1. User selects the Username of the other User
||2. System displays a menu
||3. User selects view profile menu option
||4. System displays Profile of selected User
Exceptions|
Qualities:| User profile is displayed in under 5 seconds
Constraints:| Use database of existing Users
Includes:|
Extends:|
Related Artifacts:| US 02.05.01
Notes:|
Open Issues:|
