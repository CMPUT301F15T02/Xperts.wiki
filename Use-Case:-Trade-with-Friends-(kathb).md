# Trade with Friends

UC04.01.01 ||
|---|---|
Use case name:| OfferTrade
Participating Actors:| Borrower, Owner
Goal:| Borrower offers a trade with a friend
Trigger:| Borrower presses the trade button
Precondition:| Borrower knows which item it wants to make an offer for
Postcondition:| Borrower makes an offer
Basic Flow|1. Borrower selects a Service they would like to trade for
||2. System asks the Borrower what service (if any) they will offer
||3. Borrower selects the Services they are offering
||4. System asks Borrower to confirm the trade
||5. Borrower confirms trade details
||6. System creates a new trade
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.01.01
Notes:|
Open Issues:|

UC04.01.01 ||
|---|---|
Use case name:| BeNotifiedOfOffer
Participating Actors:| Borrower, Owner
Goal:| Owner will be notified of trade offered by Borrower
Trigger:| Borrower offers a trade
Precondition:| Borrower initiates trade with Owner
Postcondition:| Owner is notified of a pending trade request
Basic Flow|1. Borrower offers a trade (Use Case OfferTrade)
||2. System creates a new trade
||3. System notifies Owner of the trade request
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.02.01
Notes:|
Open Issues:|

|  UC04.02.01 |   |
|---|---|
Use Case Name | AcceptOrDeclineTrade   |
|Actors   | Owner  |
|Goal   | Owner accepts or declines a trade  |
|Trigger   | Owner gets notification of trade request  |
| Precondition  | Owner knows what services are involved in the trade. Owner knows if they want to accept or decline the trade.  |
| Post Condition  | Owner successfully accepts or declines a trade.  |
| Flow | 1. System sends notification of trade request to Owner.  |
||2. Owner gets notification.|
||3. Owner accepts or declines request.|
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.03.01
Notes:|
Open Issues:|

|  UC04.03.01 |   |
|---|---|
|Use Case Name |OfferCounterTrade|
|Actors   |Owner|
|Goal   |Owner offers counter trade initialized with services of declined trade|
|Trigger   |Owner declines trade|
| Precondition  |Owner declines trade but wants a better trade involving the same services.|
| Post Condition  |Owner will have offered counter trade involving the same services and more|
| Basic Flow |1. Owner declines trade.|
||2. Owner offers counter trade.|
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.04.01
Notes:|
Open Issues:|


|  UC04.04.01 |   |
|---|---|
|Use Case Name |EditTrade|
|Actors   |Owner, Borrower|
|Goal   |Edit a trade or counter trade when being composed|
|Trigger   |Owner or Borrower chooses edit trade when composing a trade or counter trade.|
| Precondition  |A trade or counter trade is being composed|
| Post Condition  |The trade or counter trade is edited.|
| Flow |1. Owner or Borrower chooses to edit a trade.|
||2. Owner or Borrower makes changes to trade.|
||3. System reflects changes to trade|
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.05.01
Notes:|
Open Issues:|


|  UC04.05.01 |   |
|---|---|
|Use Case Name |DeleteTrade|
|Actors   |Borrower|
|Goal   |Borrower deletes trade or counter trade|
|Trigger   |Borrower chooses delete trade|
| Precondition  |Borrower has initiated a trade and wants to delete it|
| Post Condition  |Trade or counter trade is deleted|
| Flow |1. Borrower initiates trade.|
||2. Borrower selects delete trade.|
||3. System updates to delete trade.|
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.06.01
Notes:|
Open Issues:|



|  UC04.06.01 |   |
|---|---|
|Use Case Name |NotifyOfAcceptedTrade|
|Actors   |Owner, Borrower|
|Goal   |Both parties notified of accepted trade|
|Trigger   |Owner accepts trade and supplies comments|
| Precondition  |There is an open trade between Owner and Borrower|
| Post Condition  |On success, both Owner and Borrower receive email with trade and service information with Owner's comments on how to continue with trade, including location, time, and date.|
| Flow |1. Owner accepts trade.|
||2. Owner writes comments on when, where, and how trade will happen.|
||3. System emails Owner and Borrower with this information.|
Exceptions|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.07.01
Notes:|
Open Issues:|



|  UC04.07.01 |   |
|---|---|
|Use Case Name |BrowseMyTrades|
|Actors   |User|
|Goal   |User browses all past and current trades they're involved in|
|Trigger   |User chooses Offers option|
| Precondition  |User wants to browse their trades|
| Post Condition  |User browses all past and current trades offered to them|
| Flow |1. User selects Offers option|
||2. System loads past and current trades offered to the User|
||3. User can browse their trades.|
| Exceptions    |2. User has no past or current offers|
||2.1 System returns no trades|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.08.01
Notes:|
Open Issues:|

|  UC04.07.02 |   |
|---|---|
|Use Case Name |BrowseMyTradesAsBorrower|
|Actors   |User|
|Goal   |User browses all trades with them as borrower|
|Trigger   |User chooses Offers|
| Precondition  |User wants to browse their trades with them as borrower|
| Post Condition  |User can browse all past and current trades|
| Flow |1. User selects Offers option|
||2. System loads the User's past and current trades|
||3. User selects Outgoing option|
||4. Systems shows all trades with user as borrower|
||5. User can browse their trades involving them as borrower|
| Exceptions    |2. User has no past or current trades|
||2.1 System returns no trades|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.09.01
Notes:|
Open Issues:|

|  UC04.07.02 |   |
|---|---|
|Use Case Name |BrowseMyTradesAsOwner|
|Actors   |User|
|Goal   |User browses all trades with them as owner|
|Trigger   |User chooses Offers|
| Precondition  |User wants to browse their trades with them as owner|
| Post Condition  |User can browse all past and current trades|
| Flow |1. User selects Offers option|
||2. System loads the User's past and current trades|
||3. User selects Incoming option|
||4. Systems shows all trades with user as owner|
||5. User can browse their trades involving them as owner|
| Exceptions    |2. User has no past or current trades|
||2.1 System returns no trades|
Qualities:|
Constraints:|
Includes:|
Extends:|
Related Artifacts:| US04.09.01
Notes:|
Open Issues:|

###Unit Tests
```
import android.test.ActivityInstrumentationTestCase2;

/**
 * Created by kmbaker on 10/8/15.
 */
public class TradeTest extends ActivityInstrumentationTestCase2 {
    public TradeTest() {
        super(com.ualberta.kmbaker.project.MainActivity.class);
    }
    public void testAcceptTrade() {
        Trade trade = new Trade("Trade name");
        //trade plumbing (borrower service) for a hair cut (owner service)
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        User owner = new User();
        trade.sendNotification(owner);
        owner.acceptTrade(trade);
        assertTrue(owner.getAcceptedTrades(trade).contains(trade));
    }

    public void testDeclineTrade() {
        Trade trade = new Trade("Trade name");
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        User owner = new User();
        trade.sendNotification(owner);
        owner.declineTrade(trade);
        assertTrue(owner.getDeclinedTrades().contains(trade));
    }

    public void testOfferCounterTrade() {
        Trade trade = new Trade("Trade name");
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        User owner = new User();
        trade.sendNotification(owner);
        owner.declineTrade(trade);
        owner.offerCounterTrade(trade);
        //adds lawn mowing to plumbing (borrower's services)
        Service service3 = new Service("lawn mowing");
        trade.addBorrowerService(service3);
        assertTrue(owner.getCounteredTrades().contains(trade));
        assertEquals(trade.hasBorrowerService(service1), true);
        assertEquals(trade.hasBorrowerService(service2), true);
        assertEquals(trade.hasOwnerService(service3), true);
    }

    public void testEditTrade() {
        Trade trade = new Trade("Trade name");
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        Service service3 = new Service("calligraphy");
        Service service4 = new Service("math tutoring");
        trade.addBorrowerService(service3);
        trade.addOwnerService(service4);
        assertEquals(trade.hasBorrowerService(service3));
        assertEquals(trade.hasOwnerService(service4));
    }

    public void testDeleteTrade() {
        Trade trade = new Trade("Trade name");
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        trade.deleteTrade();
        assertNull(trade);
    }

    public void testNotifyOfAcceptedTrade() {
        Trade trade = new Trade("Trade name");
        //trade plumbing (borrower service) for a hair cut (owner service)
        Service service1 = new Service("plumbing");
        Service service2 = new Service("haircut");
        trade.setTrade(service1, service2);
        User owner = new User();
        trade.sendNotification(owner);
        owner.acceptTrade(trade);
        /* test that email sent to both owner and borrower and owner adds comments on how to continue */

    }

    public void testBrowseMyTradesAsOwner() {
        User owner = new User();
        assertNotNull(owner.browseOffers());
    }

    public void testBrowseMyTradesAsBorrower() {
        User borrower = new User();
        assertNotNull(borrower.browseTrades());
    }
}
```