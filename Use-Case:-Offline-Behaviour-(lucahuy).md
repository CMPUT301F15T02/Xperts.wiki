UC 09.01.01 & UC 09.02.01||
|---|---|
Use case name:|Push changed information (inventories and trades) when connected online
Triggering event:| System gets connection to the server
Brief description:|When the system detects connection to the server, the system pushes changed information
Actors:| Owner, Borrower, System
Precondition:| Server connection
Post-condition:| Updated set of changed information
Normal Execution Path|1. User makes inventory items and trades stored locally, until connection to server occurs then push application and expense information online
||2. System will listen if the network state changes (Wifi, Data)
||3. If network state changes, check for internet connection
Exception Path :| None. If no connection to Server, data is stored locally, by default
Test|Yes

### Pseudo Test
```java    
public class ConnectionBehaviourTest extends ActivityInstrumentationTestCase2 {
  public ConnectionBehaviourTest() {
    super(MainActivity.class);
  }

  public void testIsOnline() {
    // Code from @gar - http://stackoverflow.com/a/4009133/4451066
    ConnectivityManager cm = (ConnectivityManager) getSystemService(Context.CONNECTIVITY_SERVICE);
    NetworkInfo netInfo = cm.getActiveNetworkInfo();
 
    assertTrue(netInfo != null && netInfo.isConnectedOrConnecting());
  }
}
```  
UC 09.03.01||
|---|---|
Use case name:|View history inventories
Triggering event:| Borrower wants to view the inventories of friends that they previously looked at
Brief description:| Allows borrowers to view their history items
Actors:| Borrower
Precondition:| Borrower tells system to view history inventories 
Post-condition:| Cached inventories from device memory is loaded on to the screen
Normal Execution Path|1. Borrower tell system they would like to see their view history 
||2. System loads cached items from device memory 
||3. System displays cached items on the screen
Exception Path :| 1. There are no cached items
||1.1 System displays error message "No history found"||
Test|N/A
