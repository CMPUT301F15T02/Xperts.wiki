# Browse/Search Inventories of Friends
UC03.01.01 ||
|---|---|
Use case name:| Service Search
Participating Actors:| User
Goal:| User wishes to search the inventories of friends 
Trigger:| User selects the Search option
Precondition:| User knows the name or category of a service, User knows at least one User
Postcondition:| On success, services which match the criteria are displayed
Basic Flow|1. System prompts user to choose text query or category search
||2. User selects desired search method
||3. System asks user for search parameters
||4. User enters search parameters
||5. System parses publicly shared services in inventories of known Users for Services matching the search parameters
||6. System returns and displays the results of the search
Exceptions| 4.1.0 User doesn't enter any search parameters
||4.1.1 System displays an error
||4.1.2 System returns to step 2
Qualities:| System returns search information in under 15 seconds
Constraints:| Use existing User database
Includes:|
Extends:|
Related Artifacts:| US03.01.01, US03.01.02, US03.01.03, US03.02.01
Notes:|
Open Issues:|