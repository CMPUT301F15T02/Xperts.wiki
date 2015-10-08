# Trade with Friends
### US03.03.01

As an owner, I can accept or decline a trade.

|  UC03.03.01 |   |
|---|---|
|Use Case Name |AcceptOrDeclineTrade   |
|Actors   | Owner, Trader  |
|Goal   | Owner accepts or declines a trade  |
|Trigger   | Owner gets notification of trade request  |
| Precondition  | Owner knows what services are involved in the trade. Owner knows if they want to accept or decline the trade.  |
| Post Condition  | Owner successfully accepts or declines a trade and Trader gets a notification.  |
| Flow | 1. System sends notification of trade request to Owner.  |
||2. Owner gets notification.|
||3. Owner accepts or declines request.|
| Exceptions    | 2.1 Owner may offer counter trade - see UC03.04.01    |

### US03.04.01

As an owner, upon declining a trade I can offer a counter trade initialized with the items of the declined trade.

### US03.05.01

As a borrower or owner, when composing a trade or counter-trade I can edit the trade.

### US03.06.01

As a borrower, when composing a trade or counter-trade I can delete the trade

### US03.07.01

As an owner, if I accept a trade both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.

### US03.08.01

As an owner or borrower, I can browse all past and current trades involving me.

### US03.09.01

As an owner or borrower, I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.