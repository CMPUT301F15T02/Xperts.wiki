#Configuration
UC 10.01.01||
|---|---|
Use case name:|Download image
Triggering event:| User wants to download inventories' image 
Actors:| User
Precondition:| User wants to download image 
Post-condition:| Image is downloaded to storage
Flow:|1. User clicks on download button
||2. Dialog pops up, user confirms Yes or No
||3. Toast "Image has been saved" 
Test|N/A

UC 10.01.02||
|---|---|
Use case name:|Edit profile
Triggering event:| User wants to edit his profile 
Actors:| User
Precondition:| User wants to edit his profile
Post-condition:| User's profile is changed
Flow:|1. User clicks edit button 
||2. User changes his profile
||3. User clicks save button
Test|Yes

### Pseudo Test
```java    
public class ConfigurationTest extends ActivityInstrumentationTestCase2 implements MyObserver {
  public ConfigurationTest() {
    super(MainActivity.class);
  }

  public void testDownloaded() {
    Boolean imageDownloaded = Boolean.FALSE;
    downloadImage(imageUrl);
    assertTrue(imageDownloaded);
  }

  private Boolean listWasChanged;

  public void myNotify(MyObservable observable) {
      listWasChanged = Boolean.TRUE;
  }

  public void testListChange() {
    ArrayList<User> list = new ArrayList<>();
    // Put an addObserver
    list.addObserver(this);
    // Create a test list
    User user = new User("test"); 
    list.add(user);

    listWasChanged = Boolean.FALSE;
    // Change this user 
    list.get(0).setName("newTest");

    // we should have listWasChanged = True here
    assertTrue(listWasChanged);
  }
}
```