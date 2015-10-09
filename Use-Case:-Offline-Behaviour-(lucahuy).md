UC 09.01.01||
|---|---|
Use case name:|Owner makes service offers while offline, and push changes when system is connected online
Triggering event:|Owner makes service offers, system gets connection to server
Actors:|Owner, System
Precondition:|When the system detects connection to the server, the system pushes service offers
Postcondition:|Updated set of service offers
Flow|1. Owner makes service offers stored locally, until connection to server occurs then push the information online
||2. System will listen if there is internet connection
||3. If there is internet connection, push service offers
Exception Path:|None. If no connection to Server, data is stored locally, by default
Test|Yes

UC 09.02.01||
|---|---|
Use case name:|Borrower makes service trades while offline, and push changes when system is connected online
Triggering event:|Borrower makes service trades, system gets connection to server
Actors:|Borrower, System
Precondition:|When the system detects connection to the server, the system pushes service trades
Postcondition:|Updated set of service trades
Flow|1. Borrower trades services locally, until connection to server occurs then push the information online
||2. System will listen if there is internet connection
||3. If there is internet connection, push service trades
Exception Path:|None. If there is no connection to server, data is stored locally, by default
Test|Yes

UC 09.03.01||
|---|---|
Use case name:|View history inventories
Triggering event:|Borrower view the inventories of friends that they previously looked at
Actors:|Borrower
Precondition:|Borrower wants to view history inventories 
Post-condition:|Cached inventories from local storage is loaded on to the screen
Flow|1. Borrower clicks on viewed service offers
||2. Loads cached items from local storage
||3. Displays cached items on the screen
Exception Path:|1. There are no cached items
||2. System displays error message "No history found"||
Test|Yes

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
