# Inventory

UC1||
|---|---|
Use case name:| Remove, edit, or add item to inventory
Triggering event:| The owner wants to remove, edit, or add an item to their inventory
Brief description:| Allows owners to remove, edit, or add items to their inventory
Actors:| Owner
Input:| Owner selects to remove, edit, or add an item to inventory
Output:| The system displays the inventory.
Normal Execution Path|1. Actor opens application
||2. System loads the inventory from device memory
||3. System displays inventory to the screen
||4. UC3
||5. UC4, UC5, or UC6
Exception Path:|
Test|

UC2||
|---|---|
Use case name:| View inventory
Triggering event:| The owner wants to view their inventory and its details
Brief description:| Allows owner to view their current inventory and its details
Actors:| Owner
Input:| Owner tells the system they want to view their inventory
Output:| Inventory from device memory is loaded on to the screen
Normal Execution Path|1. Owner tells the system they want to view their inventory
||2. System loads the inventory from device memory
||3. System displays the inventory on the screen
Exception Path:| None. Inventory is created by default
Test| N/A

UC3||
|---|---|
Use case name:| View inventory items
Triggering event:| The owner wants to view each of their inventory items
Brief description:| Allows owners to view items in their inventory
Actors:| Owner
Input:| Owner selects to view inventory items
Output:| The system displays the inventory.
Normal Execution Path|1. Owner invokes UC2
||2. Owner tells the system they want to view an item
||3. System displays the item on the screen
Exception Path:|
Test|

UC4||
|---|---|
Use case name:| Choose if shareable
Triggering event:| Actor wants to choose if an item is shareable
Brief description:| Allows user to set an item in their inventor to shareable
Actors:| Owner
Input:|
Output:|
Normal Execution Path|1.
||2.
||3.
Exception Path:|
Test|

UC5||
|---|---|
Use case name:| Edit or modify inventory items
Triggering event:| Actor wants to edit or modify an item
Brief description:| Allows actor to edit or modify an inventory item
Actors:| Owner
Input:| Owner tells system to edit an item
Output:| System updates item and displays it to user
Normal Execution Path|1. UC1 or UC2
||2. Owner tells the system they want to edit a specific item
||3. Owner edits the item
||4. System updates the item in memory
||5. System displays the item on screen
Exception Path:|
Test|

UC6||
|---|---|
Use case name:| Delete inventory 
Triggering event:| Actor wants to delete an inventory item
Brief description:| Allows actor to delete an inventory item
Actors:| Owner
Input:| Owner tells the system to delete an item
Output:| System deletes item and shows updated inventory list to user
Normal Execution Path|1. UC1 or UC2
||2. Owner tells the system to delete an item
||3. System deletes the item from the inventory
||4. System display updated inventory
Exception Path:|
Test|