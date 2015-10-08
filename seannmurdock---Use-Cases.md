# Inventory


### US01.06.01
As an owner, I want the category for an item to be one of 10 relevant categories for <THINGS>.

###US01.07.01
As an owner, I want the entry of an item to have minimal required navigation in the user interface. It must be easy to describe an item.

# Friends

### US02.01.01

As an owner, I want to track people I know. Adding a textual username should be enough.

### US02.02.01

As an owner, I want to add friends

### US02.03.01

As an owner, I want to remove friends

### US02.04.01

As an owner or borrower, I will have a profile where by my contact information and city are recorded.

### US02.05.01

As an owner or borrower, I will be able to view the profile of anyone I know of including friends.

#Browse Search Inventories of Friends

###US03.01.01

As an borrower, I want to search the inventories of my friends.

###US03.01.02

As an borrower, I want to search/browse the inventories of my friends by category.

###US03.01.03

As an borrower, I want to search/browse the inventories of my friends by textual query..

###US03.02.01

As an owner, any of my publicly shared items will be browseable / searchable by my friends.

#Trade with Friends
# Trade with Friends
 UCTF1 ||
|---|---|
Use case name:| Offer a trade
Participating Actors:| Borrower, Owner
Goal:| Create a trade event
Trigger:| Borrower presses the trade button
Precondition:| Borrower knows which item it wants to make an offer for
Postcondition:| Owner is notified of a pending trade request
Basic Flow|1. Borrower selects a Service they would like to trade for
||2. System asks the Borrower what service (if any) they will offer
||3. Borrower selects the Services they are offering
||4. System asks Borrower to confirm the trade
||5. Borrower confirms trade details
||6. System creates a new trade and notifies the Owner of the pending trade
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US03.01.01, US03.02.01
Notes:|
Open Issues:|