UC 09.01.01||
|---|---|
Use case name:|AddToInventoryOffline
Participating Actors:|Owner, System
Goal:| Service is added to inventory while Owner is offline
Trigger:|Owner wants to add to inventory while offline.
Precondition:|System is not connected to server.
Postcondition:|Inventory changes are added to server.
Basic Flow|1. Owner makes inventory item stored locally.
||2.System will listen if there is internet connection
||3. If there is internet connection, push service trades
Exceptions|None. If there is no connection to server, data is stored locally, by default
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:|US09.01.01
Notes:|
Open Issues:|


UC 09.02.01||
|---|---|
Use case name:|MakeTradesOffline
Participating Actors:|Borrower, System
Goal:|A trade is saved to be uploaded when the system is connected
Trigger:|Borrower wants to make trades while offline.
Precondition:|System is not connected to the server.
Postcondition:|Updated set of service trades on server.
Basic Flow|1. Borrower trades services locally
||2. System will listen if there is internet connection
||3. If there is internet connection, push service trades
Exceptions:|None. If there is no connection to server, data is stored locally, by default
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US09.02.01
Notes:|
Open Issues:|

UC 09.03.01||
|---|---|
Use case name:|BrowseSearchHistory
Participating Actors:|Borrower
Goal:|Borrower is able to view search history
Trigger:|Borrower views the inventories of friends that they previously looked at
Precondition:|Borrower wants to view inventories of friends they've already looked at.
Postcondition:|Cached inventories from local storage is loaded on to the screen
Basic Flow|1.Borrower clicks on Search History
||2.System loads cached items from local storage
||3. System displays cached items on the screen
Exceptions|2. There are no cached items
||2.1 System displays error message "No history found"||
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts: | US 09.03.01
Notes:|
Open Issues:|

### Pseudo Test
```java    
public class BehaviourTest extends ActivityInstrumentationTestCase2 {
  public BehaviourTest() {
    super(MainActivity.class);
  }

  public void testPushOffersToServer() {
    User owner = new User("username");
    ArrayList<Service> offers = new ArrayList<>();
    
    // Owner makes service offers
    Service service = new Service("test");
    offers.add(service);
    owner.setOffers(offers);
    new IOManager().pushToServer("username", owner);

    // Owner changes his service offers
    offers.get(0).setName("newTest");
    owner.setOffers(offers);
    new IOManager().pushToServer("username", owner);
 
    // Retrieve from server
    User owner_server = new IOManager().pullFromServer("username");

    assertEquals(offers, owner_server.getOffers());
  }

  public void testPushTradesToServer() {
    User borrower = new User("username");
    ArrayList<Service> gives = new ArrayList<>();
    ArrayList<Service> receives = new ArrayList<>();
    
    // Borrower makes trade
    Service give = new Service("test");
    gives.add(give);
    Service receive = new Service("newTest");
    receives.add(service);
    borrower.setGives(gives);
    borrower.setReceives(receives);
    new IOManager().pushToServer("username", borrower);

    // Retrieve from server
    User borrower_server = new IOManager().pullFromServer("username");

    assertEquals(gives, borrower_server.getGives());
    assertEquals(receives, borrower_server.getReceives());
  }

  public void testHistoryNotEmpty() {
    ArrayList<Service> historyList = new ArrayList<>();
    Service service = new Service("test");
    historyList.add(service);
    assertFalse(historyList.size(), 0);
  }
}
```
