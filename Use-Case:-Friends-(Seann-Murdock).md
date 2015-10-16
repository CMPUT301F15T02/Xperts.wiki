#Friends
UC02.01.01  ||
|---|---|
Use case name:|AddFriend
Participating Actors:| User
Goal:| User adds a friend to their friend list 
Trigger:| User chooses the add friend option
Precondition:| User knows the textual username of the friend they want to add.
Postcondition:| On success friend is added to User's friend list
Basic Flow|1. User Navigates to the friends activity
||2. User selects "Add friend" button
||3. System asks user to input the username of the friend they would like to add to their friend list
||4. User enters the username of the other user they wish to add to their friend list 
||5. System verifies that the entered username exists
||6. System verifies that the entered username is not already in the user's friend list
||7. System adds the entered username into the user's friend list
||8. System notifies the user of the successful add  
Exceptions|5. The entered username does not exist
||5.1 System displays an error
||5.2 System returns to step 3
||6. The entered username is already in the User's friend list.
||6.1 System displays an error
||6.2 System returns to step 3
Qualities:| System responds in under 5 seconds for adding a username to a user's friends list
Constraints:| Use list/database of existing Users
Includes:|
Extends:|
Related Artifacts:| US02.01.01, US02.02.01
Notes:| Perhaps we should add the ability to add a friend directly from a User's profile.
Open Issues:|

UC02.02.01  ||
|---|---|
Use case name:|RemoveFriend
Participating Actors:| User
Goal:| User removes a friend from their friend list 
Trigger:| User chooses the remove friend option
Precondition:| User has at least one friend in their friend list
Postcondition:| On success friend is removed from User's friend list
Basic Flow|1. User Navigates to the friend list activity/menu/w/e
||2. User selects the friend they wish to remove
||3. System displays a friend menu
||4. User selects remove friend option from menu
||5. System prompts user to confirm removal
||6. User confirms
||7. System removes selected friend from User's friend list
||8. System notifies the User of a successful removal
Exceptions:|
Qualities:| System responds in under 5 seconds for removing a friend from  a User's friend list
Constraints:| Use a list/database of existing Users
Includes:|
Extends:|
Related Artifacts:| US02.03.01
Notes:| Perhaps we should add the ability to remove a friend directly from a User's profile.
Open Issues:|

UC02.03.01  ||
|---|---|
Use case name:| CreateNewUserAccount
Participating Actors:| User
Goal:| Create a new User in the application database
Trigger:|User selects the Signup button from the main screen
Precondition:|The User wants to create an account for the application and knows what username they would like to have
Postcondition:|A new User account is created
Basic Flow|1. User selects the Sign up button from the main screen 
||2. System prompts User to enter an email address and username
||3. User enters their email address and username
||4. System verifies that the entered email is a real email
||5. System verifies that the entered email is not already in use in the system
||6. System verifies that the entered username is not already in use in the system
||7. System asks User for additional information (Contact information, City, ...)
||8. User enters their information
||9. System stores the user information 
Exceptions|4. Email is not real/incorrectly formatted
||4.1 System displays an error
||4.2 System returns to step 2
||5. Email is already in use in the system
||5.1 System displays an error
||5.2 System returns to step 2
||6. Username is already in use
||6.1 System displays an error
||6.2 System returns to step 2
Qualities:|System stores and creates a new user in under 5 seconds
Constraints:| Use database of existing Users
Includes:|
Extends:|
Related Artifacts:|US02.04.01
Notes:|
Open Issues:|

UC02.04.01  ||
|---|---|
Use case name:| ViewProfile
Participating Actors:| User(1), User(2) 
Goal:| View the profile of known User
Trigger:| User selects the Username of another User
Precondition:| User is presented with the Username of another User
Postcondition:| Profile of other User is displayed
Basic Flow|1. User selects the Username of the other User
||2. System displays a menu
||3. User selects view profile menu option
||4. System displays Profile of selected User
Exceptions|
Qualities:| User profile is displayed in under 5 seconds
Constraints:| Use database of existing Users
Includes:|
Extends:|
Related Artifacts:| US 02.05.01
Notes:|
Open Issues:|

UC02.05.01  ||
|---|---|
Use case name:| ViewMyProfile
Participating Actors:| User(1)
Goal:| View the users own profile
Trigger:| User selects the my profile button
Precondition:| User wants to see their own profile
Postcondition:| Profile of User is displayed
Basic Flow|1. User selects My Profile button
||2. System displays the user's profile containing their contact information
Exceptions|
Qualities:| User profile is displayed in under 5 seconds
Constraints:| Use database of existing Users
Includes:|
Extends:|
Related Artifacts:| US 02.04.01
Notes:|
Open Issues:|

#Unit tests
```
import android.test.ActivityInstrumentationTestCase2;

/**
 * Created by murdock on 10/8/15.
 */
public class FriendTest extends ActivityInstrumentationTestCase2 {
    public FriendTest() {
        super(com.ualberta.murdock.project.MainActivity.class);
    }
    public void testAddFriend() {
		User user = new User("Bob");
		User user2 = new User("Jan");
		user.addfriend(Jan);
		assertTrue(user.getFriends().contains(Jan);
    }
	
	public void testHasFriend() {
		User user = new User("Bob");
		User user2 = new User("Jan");
		user.addfriend(Jan);
		assertEquals(user.addfriend(Jan), 0); //have addfriend return 1 on success 0 on failure
	}
	
	public void testFriendNameDoesNotExist() {
		User user = new User("Bob");
		User user2 = new User("Jan");
		assertEquals(user.addfriend(asd1q2dasd), 0); //have addfriend return 1 on success 0 on failure
    }
    
	public void testRemoveFriend() {
		User user = new User("Bob");
		User user2 = new User("Jan");
		assertEquals(user.addfriend(Jan), 1); //have addfriend return 1 on success 0 on failure
		user.removefriend(Jan);
		assertFalse(user.getFriends().contains(Jan);
	}
	
	public void testViewProfile() {
		User user = new User("Bob");
		User user2 = new User("Jan");
		User user3 = new User("Ben");
		user.addfriend(Jan);
		assertEquals(user.navigateprofile(user2),1); //User can see profile of friend 
		assertEquals(user.navigateprofile(user3),1); //User can see profile of non-friend
                assertEquals(user.navigateprofile(user),1); // User can see their own profile
	}
}
```	

   