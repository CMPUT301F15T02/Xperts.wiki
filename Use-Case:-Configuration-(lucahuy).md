UC 10.01.01||
|---|---|
Use case name:|ToggleImageDownload
Participating Actors:|User
Goal:| System should only download images when image downloading is enabled. Images should not be downloaded if disabled.
Triggering event:|User tells the system to either allow or disallow image downloading
Precondition:|User wants to allow or disable image downloads
Post-condition:|System either starts or stops downloading new images
Flow:|1. User selects Settings in their profile
||2. User can disable image downloading
||3. System responds accordingly
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts: | US 10.01.01
Notes:|
Open Issues:|



UC 10.01.02||
|---|---|
Use case name:|EditProfile
Participating Actors:|User
Goal:| Change user's profile
Triggering event:|User edits their profile 
Precondition:|User wants to edit their profile
Post-condition:|User's profile is changed
Flow:|1. User clicks edit profile button 
||2. User changes his profile
||3. User clicks save button
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts: | US 10.02.01
Notes:|
Open Issues:|

### Pseudo Test
```java    
public class ConfigurationTest extends ActivityInstrumentationTestCase2 implements MyObserver {
  public ConfigurationTest() {
    super(MainActivity.class);
  }

  private Boolean imageDownloaded;

  public void notifyDownloaded() {
    imageDownloaded = Boolean.TRUE;
  }

  public void testDownloaded() {
    imageDownloaded = Boolean.FALSE;
    new DownloadManager(this).downloadImage(imageUrl);
    assertTrue(imageDownloaded);
  }

  private Boolean profileWasChanged;

  public void notifyProfile() {
    profileWasChanged = Boolean.TRUE;
  }

  public void testProfileChange() {
    User user = new User("username");
    profileWasChanged = Boolean.FALSE;
    user.addObserver(this);
    user.setName("test"); 
    assertTrue(profileWasChanged);
  }
}
```
