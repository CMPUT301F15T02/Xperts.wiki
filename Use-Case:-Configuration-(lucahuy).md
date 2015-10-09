UC 10.01.01||
|---|---|
Use case name:|DownloadImage
Participating Actors:|User
Goal:| An image is downloaded to a user's local storage
Triggering event:|User downloads service's image 
Precondition:|User wants to download service's image 
Post-condition:|Image is downloaded to local storage
Flow:|1. User clicks on download button
||2. Dialog pops up, user confirms Yes or No
||3. If Yes, Toast "Image has been saved" 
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
Goal:| An image is downloaded to a user's local storage
Triggering event:|User wants to edit their profile 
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
