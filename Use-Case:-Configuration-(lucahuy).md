UC 10.01.01||
|---|---|
Use case name:|Download image
Triggering event:|User downloads service's image 
Actors:|User
Precondition:|User wants to download service's image 
Post-condition:|Image is downloaded to local storage
Flow:|1. User clicks on download button
||2. Dialog pops up, user confirms Yes or No
||3. If Yes, Toast "Image has been saved" 
Test|Yes

UC 10.01.02||
|---|---|
Use case name:|Edit profile
Triggering event:|User edits his profile 
Actors:|User
Precondition:|User wants to edit his profile
Post-condition:|User's profile is changed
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

  private Boolean imageDownloaded;

  public void notifyDownloaded(MyObserver observer) {
    imageDownloaded = Boolean.TRUE;
  }

  public void testDownloaded() {
    imageDownloaded = Boolean.FALSE;
    new DownloadManager().downloadImage(imageUrl);
    assertTrue(imageDownloaded);
  }

  private Boolean profileWasChanged;

  public void notifyProfile(MyObserver observer) {
    profileWasChanged = Boolean.TRUE;
  }

  public void testProfileChange() {
    User user = new User("username");
    profileWasChanged = Boolean.FALSE;
    user.setName("test"); 
    assertTrue(profileWasChanged);
  }
}
```
