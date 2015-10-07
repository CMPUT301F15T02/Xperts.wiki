# Offline Behaviour - will be executed by Huy

### US09.01.01
As an owner, I want to make inventory items while offline, and push application and expense information online once I get connectivity.

### US09.02.01
As a borrower, I want to make trades while offline, and push application and expense information online once I get connectivity.

### US09.03.01
As a borrower, I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.


# Configuration

### US10.01.01
As a user, I should be to specify if I download images or not.

### US10.02.01
As a user, I should be to edit my profile.


UC 09.01.01||
|---|---|
Use case name:|Push changed information when connected online
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the system pushes changed information
Actors:| System
Input:| Server connection
Output:| Updated set of changed information
Normal Execution Path|1. User changes information and makes inventory items stored locally, until connection to server occurs then push application and expense information online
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
Exception Path :| 2. There are no cached items
||2.1 System displays error message "No history found"||
Test|N/A