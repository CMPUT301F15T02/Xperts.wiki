# Offline Behaviour

UC 09.01.01 & UC 09.02.01||
|---|---|
Use case name:|Push changed information (inventories and trades) when connected online
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the system pushes changed information
Actors:| System
Input:| Server connection
Output:| Updated set of changed information
Normal Execution Path|1. User makes inventory items and trades stored locally, until connection to server occurs then push application and expense information online
||2. System will listen if the network state changes (Wifi, Data)
||3. If network state change, check for internet connection
Exception Path :| None. If no connection to Server, data is stored locally, by default
Test|N/A

UC 09.03.01||
|---|---|
Use case name:|View history inventories
Triggering event:| Borrower wants to view the inventories of friends that they previously looked at
Brief description:| Allows borrowers to view their history items
Actors:| Borrower
Input:| Borrower tells system to view history inventories 
Output:| Cached inventories from device memory is loaded on to the screen
Normal Execution Path|1. Borrower tell system they would like to see their view history 
||2. System loads cached items from device memory 
||3. System displays cached items on the screen
Exception Path :| 1. There are no cached items
||1.1 System displays error message "No history found"||
Test|N/A

UC 10.01.01||
|---|---|
Use case name:|Download image
Triggering event:| User wants to download inventories' image 
Brief description:| Allows user to download image
Actors:| User
Input:| User tells system to download image 
Output:| Image is downloaded to storage
Test|N/A

UC 10.01.02||
|---|---|
Use case name:|Edit profile
Triggering event:| User wants to edit his profile 
Brief description:| Allows user to edit his profile
Actors:| User
Input:| User edits his profile
Output:| User's profile is changed
Test|N/A