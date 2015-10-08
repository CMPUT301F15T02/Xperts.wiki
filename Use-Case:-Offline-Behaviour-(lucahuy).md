UC 09.01.01 & UC 09.02.01||
|---|---|
Use case name:|Push changed information (inventories and trades) when connected online
Triggering event:| System gets connection to the server
Actors:| Owner, Borrower, System
Precondition:| When the system detects connection to the server, the system pushes changed information
Post-condition:| Updated set of changed information
Flow|1. User makes inventory items and trades stored locally, until connection to server occurs then push application and expense information online
||2. System will listen if the network state changes (Wifi, Data)
||3. If network state changes, check for internet connection
Exception Path :| None. If no connection to Server, data is stored locally, by default
Test|Yes

UC 09.03.01||
|---|---|
Use case name:|View history inventories
Triggering event:| Borrower wants to view the inventories of friends that they previously looked at
Actors:| Borrower
Precondition:| Borrower wants to view history inventories 
Post-condition:| Cached inventories from device memory is loaded on to the screen
Flow|1. Borrower tell system they would like to see their view history 
||2. System loads cached items from device memory 
||3. System displays cached items on the screen
Exception Path :| 1. There are no cached items
||2. System displays error message "No history found"||
Test|Yes

### Pseudo Test
```java    
public class BehaviourTest extends ActivityInstrumentationTestCase2 {
  public BehaviourTest() {
    super(MainActivity.class);
  }

  public void testPushToServer() {
    ArrayList<Service> services = new ArrayList<>();
    
    // User make inventories
    Service service = new Service("test");
    services.add(service);
    pushToServer(services);

    // User changes his inventory
    service = new Service("newTest");
    services.add(service);
    pushToServer(services);
 
    // Retrieve from server
    ArrayList<Service> servicesServer = pullFromServer();

    assertSame(servicesServer.get(servicesServer.size()-1), service);
  }

  public void testHistoryNotEmpty() {
    ArrayList<Service> historyList = new ArrayList<>();
    Service service = new Service("test");
    historyList.add(service);
    assertFalse(historyList.size(), 0);
  }
}
```