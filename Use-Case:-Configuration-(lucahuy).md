UC 10.01.01||
|---|---|
Use case name:|DownloadImage
Triggering event:|User downloads service's image 
Actors:|User
Precondition:|User wants to download service's image 
Post-condition:|Image is downloaded to local storage
Flow:|1. User clicks on download button
||2. Dialog pops up, user confirms Yes or No
||3. If Yes, Toast "Image has been saved" 
Related Artifacts: | US 10.01.01

UC 10.01.02||
|---|---|
Use case name:|EditProfile
Triggering event:|User wants to edit their profile 
Actors:|User
Precondition:|User wants to edit their profile
Post-condition:|User's profile is changed
Flow:|1. User clicks edit profile button 
||2. User changes his profile
||3. User clicks save button
Related Artifacts: | US 10.02.01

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
