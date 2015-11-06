# Browse/Search Inventories of Friends
UC03.01.01 ||
|---|---|
Use case name:| ServiceSearch
Participating Actors:| User
Goal:| User wishes to search the inventories of friends 
Trigger:| User selects the Browse option
Precondition:| User has friends with services
Postcondition:| On success, services belonging to the users friends are shown
Basic Flow|1. User selects browse option 
||2. System parses services in inventories of known User's friends for Services
||3. System displays the services to the user
Exceptions| 4.1.0 User doesn't have any friends, or his friends have no services
||4.1.1 System displays an message to the user telling him he has no friends, or his friends have no services
||4.1.2 System returns to step 1
Qualities:| System returns services in under 15 seconds
Constraints:| Use existing User database
Includes:|
Extends:|
Related Artifacts:| US03.01.01
Notes:|
Open Issues:|

UC03.02.01 ||
|---|---|
Use case name:| ServiceTextSearch
Participating Actors:| User
Goal:| User wishes to search the inventories of friends by Text Query
Trigger:| User selects the Search option
Precondition:| User knows the name of a service they wish to view, User knows at least one User
Postcondition:| On success, services which match the criteria are displayed
Basic Flow|1. User selects Browse Services button
||2. System displays all friends services
||3. User Selects search glass button
||4. System displays text query search box
||5. User enters a text query
||6. System returns and displays only the services that match this query
Exceptions| 
Qualities:| System returns search information in under 15 seconds
Constraints:| Use existing User database
Includes:|
Extends:|
Related Artifacts:|  US03.01.03
Notes:|
Open Issues:|

UC03.03.01 ||
|---|---|
Use case name:| ServiceCategorySearch
Participating Actors:| User
Goal:| User wishes to search the inventories of friends by category
Trigger:| User selects the Search option
Precondition:| User knows the  category of a service they wish to browse, User knows at least one User
Postcondition:| On success, services which match the criteria are displayed
Basic Flow|1. User selects Browse Services button
||2. System displays all friends services
||3. User Selects Category Drop down menu
||4. System displays drop down menu pop up
||5. User Selects a Category
||6. System returns and displays only the services that match this category
Exceptions| 
Qualities:| System returns search information in under 15 seconds
Constraints:| Use existing User database
Includes:|
Extends:|
Related Artifacts:|  US03.01.02
Notes:|
Open Issues:|

UC03.04.01 ||
|---|---|
Use case name:| SetServicePrivacy
Participating Actors:| User
Goal:| User only sees publicly shared items
Trigger:| User selects the browse option
Precondition:| User has friends with services that are both private and public
Postcondition:| On success, User only sees the services that are public
Basic Flow|1. User selects browse option
||2. System parses publicly shared services in inventories of User's friends for Services
||3. System displays public services belonging to User's friends
Exceptions| 
Qualities:| System returns results under 15 sec. 
Constraints:| Use existing User database
Includes:|
Extends:|
Related Artifacts:|  US03.02.01
Notes:|
Open Issues:|


#Unit Tests
```
import android.test.ActivityInstrumentationTestCase2;

/**
 * Created by murdock on 10/8/15.
 */
public class SearchTest extends ActivityInstrumentationTestCase2 {
    public FriendTest() {
        super(com.ualberta.murdock.project.MainActivity.class);
    }
	
	public void testServiceList() {
		Service service = new Service();
		ServiceList servicelist = new ServiceList();
		servicelist.add(service);
		assertTrue(servicelist.contains(service));
		assertFalse(servicelist.contains(notservice));
    }
	
	public void testCategorySearch() {
		Service service = new Service();
		service.setcategory("Mechanical");
		ServiceList servicelist = new ServiceList();
		servicelist.add(service);
		assertTrue(servicelist.contains(service));
		assertEquals(servicelist.CategorySearch(Mechanical), service);
    }
	
	public void testTextQuery() {
		Service service = new Service();
		service.setname("Carpenter");
		ServiceList servicelist = new ServiceList();
		servicelist.add(service);
		assertTrue(servicelist.contains(service));
		assertEquals(servicelist.TextquerySearch(Carpenter), service);
    }
	
	public void testBrowseInventory() {
		User user = new User();
		Service service = new Service();
		user.addService(service);
		assertTrue(user.servicelist.browse(),service);
	}
		
	public void testSearchInventory() {
		User user = new User();
		Service service = new Service();
		service.setcategory("Mechanical");
		service.setname("Knitting");
		user.addService(service);
		assertTrue(user.servicelist.TextquerySearch(Knitting),service);
		assertTrue(user.servicelist.CategorySearch(Mechanical),service);
	}

        public void testServiceVisibility() {
               User user = new User();
               User user2 = new User();
               Service service = new Service();
	       Service.setPrivate("True");
               user.addService(service);
               assertFalse(user2.servicelist.contains(service)); //not visible to others
               assertTrue(user.servicelist.contains(service));  // visible to self
        }

}