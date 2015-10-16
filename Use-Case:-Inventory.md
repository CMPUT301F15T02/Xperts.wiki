# Exception Paths

Name||
|---|---|
EP1:| 1. Server is down
|| 2. System displays "Can't Connect to Server"
EP2:| 1. No services in inventory
|| 2. System displays empty inventory "Add a service"

# Inventory

UC01.01.01||
|---|---|
Use Case Name:| ViewInventory
Actors:| Owner
Goal:| Owner wants to view their inventory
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
Related Artifacts:| US 01.02.01
Notes:|
Open Issues:|
Test Description:| Test if an owner can view their inventory
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.02.01||
|---|---|
Use Case Name:| ViewInventoryService
Actors:| Owner
Goal:| Owner wants to view an inventory service
Triggering event:| The owner selects an inventory service
Precondition:| System must display inventory
Postcondition:| System must display service
Normal Execution Path| 1. Owner invokes UC01.01.01
|| 2. Owner tells the system they want to view a service
|| 3. System displays the service to the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US 01.03.01
Notes:|
Open Issues:|
Test Description:| Test if owner can view a service they offer
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.03.01||
|---|---|
Use Case Name:| AddInventoryService
Actors:| Owner
Goal:| Owner wants to add a service to the inventory
Triggering event:| Actor selects add a service
Precondition:| System must display inventory
Postcondition:| System must add the service
Normal Execution Path|1. UC01.02.01
||2. Owner tells the system to add a service
||3. System brings up edit screen for new item
||4. System displays the updated service to the screen
Exception Path:| None
Qualities:|The navigation path to add a service must be as short as possible.
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US 01.01.01, US 01.07.01
Notes:|
Open Issues:|
Test Description:| Test if owner can add a service to their inventory
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.04.01||
|---|---|
Use case name:| EditService
Actors:| Owner
Goal:| Owner wants to edit a service
Triggering event:| Owner selects to edit a service
Precondition:| Owner must have an inventory with items to edit
Postcondition:| System updates service and displays it to user
Normal Execution Path| 1. UC01.02.01
|| 2. Owner tells the system they want to edit a specific item
|| 3. Owner edits the item
|| 4. Owner selects finish
|| 5. System updates the service
|| 6. System displays the service to the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US 01.01.01, US 01.04.01
Notes:|
Open Issues:|
Test Description:|
Test Source:|

UC01.05.01||
|---|---|
Use case name:| DeleteService
Actors:| Owner
Goal:| Owner wants to delete a service
Triggering event:| Owner selects to delete a service
Precondition:| Owner must have a service to delete in the inventory
Postcondition:| System deletes item and shows updated inventory list to user
Normal Execution Path| 1. UC01.02.01
|| 2. Owner tells the system to delete an item
|| 3. System deletes the item from the inventory
|| 4. System displays updated inventory
Exception Path:| 3. System unable to delete a service
|| 4. System displays "Unable to delete service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US 01.01.01, US 01.05.01
Notes:|
Open Issues:|
Test Description:| Test if owner can delete a service
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.06.01||
|---|---|
Use Case Name:| ChooseIfShareable
Actors:| Owner
Goal:| Owner wants to set if a service is shareable
Triggering event:| Actor selects if a service is shareable
Precondition:| System must display service
Postcondition:| System must update the service
Normal Execution Path|1. UC01.02.01
||2. Owner tells the system if an item is shareable
||3. System updates if a service is shareable or not 
||4. System displays the updated service to the screen
Exception Path:| None
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US 01.03.01 (second one)
Notes:|
Open Issues:|
Test Description:| Testif an owner can make a service shareable
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.07.01||
|---|---|
Use Case Name:| ChooseServiceCategory
Actors:| Owner
Goal:| Owner wants to choose the category of a service
Triggering event:| Owner selects the category for a service
Precondition:| Owner must have a service to delete in the inventory
Postcondition:| System updates service category and displays service
Normal Execution Path| 1. UC01.02.01
|| 2. Owner tells the system to update service category
|| 3. System updates the category of the service
|| 4. System displays the updated service
Exception Path:| 3. System unable to delete a service
|| 4. System displays "Unable to delete service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US 01.06.01
Notes:|
Open Issues:|
Test Description:| Test if owner can select a category
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)

UC01.08.01||
|---|---|
Use Case Name:| DescribeService
Actors:| Owner
Goal:| Owner wants to describe a service
Triggering event:| Owner selects to describe a service
Precondition:| Owner must have a service to describe
Postcondition:| System displays the service description
Normal Execution Path| 1. UC01.02.01
|| 2. Owner provides the description of service
|| 3. System updates the description
|| 4. System displays the services description
Exception Path:| 3. System unable to update service
|| 3.1 System displays "Unable to update service"
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US 01.07.01
Notes:|
Open Issues:|
Test Description:| Test if owner can add a description
Test Source:| [InventoryTest](https://github.com/CMPUT301F15T02/Xperts/blob/master/xpertsAppTest/src/InventoryTest.java)
