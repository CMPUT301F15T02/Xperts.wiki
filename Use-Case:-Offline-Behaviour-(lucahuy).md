UC 09.01.01||
|---|---|
Use case name:|AddToInventoryOffline
Participating Actors:|Owner, System
Goal:| Service is added to inventory while Owner is offline
Trigger:|Owner wants to add to inventory while offline.
Precondition:|System is not connected to server.
Postcondition:|Inventory changes are added to server.
Basic Flow|1. Owner makes inventory item stored locally.
||2. System will listen if there is internet connection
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
Basic Flow|1. Borrower clicks on Search History
||2. System loads cached items from local storage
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

  /* 
  Services and Trades should be done in offline mode first, changes are saved in local storage.
  Then System write changes to server when internet connection is detected.
  */
 
  // Test that a service offer is added offline
  public void testAddOffersOffline() {
    User owner = new User("username");
    ArrayList<Service> offers = new ArrayList<>();

    // Owner makes service offers offline
    Service service = new Service("test");
    offers.add(service);
    owner.setOffers(offers);

    // Saves to local storage
    new IOManager().writeToFile(owner);

    User ownerLocal = new IOManager().loadFromFile("username");
    assertEquals(offers, ownerLocal.getOffers());
  }

  // Test that an offline service offer is added to server when internet connection is detected  
  public void testPushOffersToServer() {
    // Loads user from local storage
    User ownerLocal = new IOManager().loadFromFile("username");

    // Writes to server (if internet is detected) 
    new IOManager().pushToServer(ownerLocal);

    // Owner changes his service offers offline
    ownerLocal.getOffers.get(0).setName("newTest");

    // Writes change to local storage
    new IOManager().writeToFile(ownerLocal);
   
    // Writes change to server (if internet is detected)
    new IOManager().pushToServer(ownerLocal);

    // Retrieves from server
    User ownerServer = new IOManager().pullFromServer("username");

    assertEquals(ownerLocal.getOffers(), ownerServer.getOffers());
  }

  // Test that a trade can be done offline
  public void testTradeOffline() {
    User borrower = new User("username");
    ArrayList<Service> gives = new ArrayList<>();
    ArrayList<Service> receives = new ArrayList<>();

    // Borrower makes trade offline
    Service give = new Service("test");
    gives.add(give);
    Service receive = new Service("newTest");
    receives.add(service);
    borrower.setGives(gives);
    borrower.setReceives(receives);

    // Writes trade to local storage
    new IOManager().writeToFile(borrower);

    User borrowerLocal = new IOManager().loadFromFile("username");
    assertEquals(gives, borrowerLocal.getGives());
    assertEquals(receives, borrowerLocal.getReceives());
  }

  // Test that an offline trade can be written to server if internet is detected  
  public void testPushTradesToServer() {
    // Loads borrower from local storage
    User borrowerLocal = new IOManager().loadFromFile("username");

    // Writes to server (if internet is detected) 
    new IOManager().pushToServer(borrowerLocal);

    // Retrieves from server
    User borrowerServer = new IOManager().pullFromServer("username");

    assertEquals(borrowerLocal.getGives(), borrowerServer.getGives());
    assertEquals(borrowerLocal.getReceives(), borrowerServer.getReceives());
  }

  // Test borrower's search history 
  public void testSearchHistory() {
    User borrower = new User("username");
    Service service = new Service("test");
    borrower.getHistoryList().add(service);
    assertFalse(borrower.getHistoryList().size(), 0);
  }
}
```