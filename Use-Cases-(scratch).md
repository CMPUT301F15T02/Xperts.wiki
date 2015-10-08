# Exception Paths
Name||
|---|---|
EP1:| 1. Server is down
|| 2. System displays "Can't Connect to Server"
EP2:| 1. No services in inventory
|| 2. System displays empty inventory "Add a service"

# Inventory

UCI1||
|---|---|
Use case name:| View inventory
Actors:| Owner
Goal:| Owner wants to view their current inventory and its details
Triggering event:| Owner selects their inventory
Precondition:| Server must be available
Postcondition:| System must display inventory
Normal Execution Path| 1. Owner tells the system they want to view their inventory
|| 2. System loads the inventory
|| 3. System displays the inventory on the screen
Exception Path:| 2. EP1
|| 3. EP2
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI2||
|---|---|
Use case name:| View an inventory service
Actors:| Owner
Goal:| Owner wants to view an inventory service
Triggering event:| The owner wants to view an inventory service
Precondition:| System must display inventory
Postcondition:| System must display service
Normal Execution Path| 1. Owner invokes UCI1
|| 2. Owner tells the system they want to view a service
|| 3. System displays the service on the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI3||
|---|---|
Use case name:| Choose if shareable
Actors:| Owner
Goal:| Owner wants to set if a service is shareable
Triggering event:| Actor wants to choose if an item is shareable
Precondition:| System must display service
Postcondition:| System must update the service
Normal Execution Path|1. UCI2
||2. Owner tells the system if an item is shareable
||3. System updates if a service is shareable or not 
||4. System displays the updated service to the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI4||
|---|---|
Use case name:| Edit or modify inventory items
Actors:| Owner
Goal:| Allows actor to edit or modify an inventory item
Triggering event:| Actor wants to edit or modify an item
Precondition:| Owner must have an inventory with items to edit
Postcondition:| System updates item and displays it to user
Normal Execution Path|1. UCI2
||2. Owner tells the system they want to edit a specific item
||3. Owner edits the item
||4. System updates the service
||5. System displays the service to the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI5||
|---|---|
Use case name:| Delete inventory
Actors:| Owner
Goal:| Allows owner to delete a service
Triggering event:| Owner wants to delete a service
Precondition:| Owner must have a service to delete in the inventory
Postcondition:| System deletes item and shows updated inventory list to user
Normal Execution Path| 1. UCI2
|| 2. Owner tells the system to delete an item
|| 3. System deletes the item from the inventory
|| 4. System displays updated inventory
Exception Path:| 3. System unable to delete a service
|| 4. System displays "Unable to delete service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI6||
|---|---|
Use case name:| Choose service category
Actors:| Owner
Goal:| Allows owner to choose the category for a service
Triggering event:| Owner wants to choose the category for a service
Precondition:| Owner must have a service to delete in the inventory
Postcondition:| System deletes item and shows updated inventory list to user
Normal Execution Path| 1. UCI2
|| 2. Owner tells the system to delete an item
|| 3. System deletes the item from the inventory
|| 4. System displays updated inventory
Exception Path:| 3. System unable to delete a service
|| 4. System displays "Unable to delete service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

UCI7||
|---|---|
Use case name:| Describe a service
Actors:| Owner
Goal:| Allows owner to choose the category for a service
Triggering event:| Owner wants to choose the category for a service
Precondition:| Owner must have a service to delete in the inventory
Postcondition:| System deletes item and shows updated inventory list to user
Normal Execution Path| 1. UCI2
|| 2. Owner tells the system to delete an item
|| 3. System deletes the item from the inventory
|| 4. System displays updated inventory
Exception Path:| 3. System unable to delete a service
|| 4. System displays "Unable to delete service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|
Notes:|
Open Issues:|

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
