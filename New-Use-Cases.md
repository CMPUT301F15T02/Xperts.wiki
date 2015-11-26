####US04.10.01
As an owner, I can set a trade to complete when the owner carries out the service for the borrower and the service is now available again.

UC04.10.01 ||
|---|---|
Use case name:| CompleteTrade
Participating Actors:| Borrower, Owner
Goal:| Owner sets trade to complete when Owner finishes service for the Borrower
Trigger:| Owner completes the service
Precondition:| Owner finishes service for the Borrower
Postcondition:| Trade is set to complete
Basic Flow|1. Owner completes service for the Borrower
||2. Owner sets trade to complete
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.10.01
Notes:|
Open Issues:|


####US04.11.01
As an owner or borrower, a trade is considered current and in-progress while the service has not been completed.

UC04.11.01 ||
|---|---|
Use case name:| In-progressTrade
Participating Actors:| Borrower, Owner
Goal:| Trade state is in-progress while service has not been completed
Trigger:| Owner accepts trade
Precondition:| Trade accepted but service not yet completed by the Owner
Postcondition:| Trade state is in-progress while waiting for service to be completed
Basic Flow|1. Owner accepts trade and service has not been completed yet
||2. System sets trade state to in-progress
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.11.01
Notes:|
Open Issues:|

####US04.12.01
As an owner or borrower, I should be able to browse in-progress trades, and complete trades.

UC04.12.01 ||
|---|---|
Use case name:| BrowseInProgressAndCompleteTrades
Participating Actors:| User
Goal:| User browses in-progress and complete trades
Trigger:| User chooses in-progress or complete filter on Trades page
Precondition:| User wants to browse their in-progress and complete trades
Postcondition:| User browses all their in-progress and complete trades
Basic Flow|1. User selects in-progress or complete filter on Trades page
||2. System loads all in-progress or complete trades
Exceptions|2. User has no in-progress or complete trades
||2.1 System returns no trades
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.12.01
Notes:|
Open Issues:|

##Item Geolocation (Option 1)
####US11.01.01
As an owner, I want to have a default geolocation (Lat/Long) that will be assigned to my services.

UC11.01.01 ||
|---|---|
Use case name:| AssignDefaultLocation
Participating Actors:| System
Goal:| Default geolocation assigned to services
Trigger:| New service created
Precondition:| Service is created
Postcondition:| Geolocation assigned to service
Basic Flow|1. Service created, user presses save button
||2. System assigns current location as default
||3. System creates service
Exceptions|2. Location services are turned off
||2.1 Last saved location is added as default
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US11.01.01
Notes:|
Open Issues:|

####US11.02.01
As a user, I should be able to search for services near my current location (GPS or Lat/long). E.g. dog walkers within 2 km.

UC11.02.01 ||
|---|---|
Use case name:| SearchNearCurrentLocation
Participating Actors:| User
Goal:| User searches for services within 2km of their current location
Trigger:| User selects Search Nearby option
Precondition:| User has geolocation services turned on and has friends with services
Postcondition:| Services located within 2km of the User are shown
Basic Flow|1. User selects Search Nearby option
||2. System parses services in inventories of User's friends for services with a location within 2km of the User
||3. System displays the services to the user
Exceptions|2. User doesn't have any friends, or the friends don't have services
||2.1 System doesn't display anything
||2. User's location services aren't turned on
||2.1 System shows message saying location isn't turned on
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US11.02.01
Notes:|
Open Issues:|

####US11.03.01
As an owner, I should be able use the GPS to determine my geolocation.

UC11.03.01 ||
|---|---|
Use case name:| GetGeolocation
Participating Actors:| User, System
Goal:| Determine current geolocation
Trigger:| User selects See Current Location option
Precondition:| User has geolocation services turned on
Postcondition:| System displays coordinates of current location
Basic Flow|1. User selects See Current Location option
||2. System displays User's current coordinates
Exceptions|2. Location services are turned off
||2.1 System displays message saying location services are not turned on
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US11.03.01
Notes:|
Open Issues:|

####US11.04.01
As an owner, I should be able to specifically edit the geolocation of each individual service -- services could be located in different locations.

UC11.04.01 ||
|---|---|
Use case name:| EditServiceLocation
Participating Actors:| Owner
Goal:| Owner edits the geolocation of a service
Trigger:| Owner selects edit service and changes location
Precondition:| Owner has a service to edit
Postcondition:| Service has location Owner changed it to
Basic Flow|1. Owner selects Edit option for a service
||2. Owner changes location field
||3. Owner selects Save button
||4. System updates the service
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US11.04.01
Notes:|
Open Issues:|

##Top Traders (Option 2)
####US12.01.01
As a user, I should be able to see friends and users who are top-traders. Top traders are users with successful (current, in-progress, and complete) trades. The more successful traders, the more top the trader.

UC12.01.01 ||
|---|---|
Use case name:| SeeTopTraders
Participating Actors:| User
Goal:| User sees other users with trades that are current, in-progress and complete
Trigger:| User selects top-traders filter on Friends page
Precondition:| User want to see users who are top-traders
Postcondition:| User sees friends and users who are top-traders
Basic Flow|1. User selects top-traders filter
||2. System loads friends and users ordered by how many successful trades they have
Exceptions|2. There are no other users
||2.1 System returns no top-traders
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US12.01.01
Notes:|
Open Issues:|

##Item Cloning (Option 2)
####US13.01.01
As an owner, I should be able to clone another user's service, if I offer it. E.g. I offer the same snow shoveling service as my friend and I don't want to type it in again.

UC13.01.01 ||
|---|---|
Use case name:| CloneService
Participating Actors:| User
Goal:| User clone's another user's service
Trigger:| User selects clone service on another user's service
Precondition:| User wants to offer same service as another user and wants to clone it
Postcondition:| User has new service with same information as other user
Basic Flow|1. User selects clone service
||2. System creates new service for user and fills in all service information with the same info as cloned service
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US13.01.01
Notes:|
Open Issues:|