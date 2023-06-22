[Back to Card Features](TrelloClient#card-features)

Add a Card

## Signature
```cs
/// <summary>
/// Add a Card
/// </summary>
/// <param name="card">The Card to Add</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>The Added Card</returns>
public async Task<Card> AddCardAsync(Card card, CancellationToken cancellationToken = default) {...}
```
### Examples

- [E-Learning video](https://youtu.be/VBRfjHnCtyA)

```cs
string listIdToAddTheCardTo = "63d128787441d05619f44dbe"; //Use 'TrelloClient.GetListsOnBoardAsync()' to find real list Ids

//Add a simple Card
var newSimpleCard = new Card(listIdToAddTheCardTo, "My Card Name/Title");
var addedSimpleCard = await _trelloClient.AddCardAsync(newSimpleCard);

//Add various things on a card
var newAdvancedCard = new Card(listIdToAddTheCardTo, "My Advanced Card Name/Title", "My Description");
newAdvancedCard.Start = DateTimeOffset.Now;
newAdvancedCard.Due = DateTimeOffset.Now.AddDays(7);
newAdvancedCard.Cover = new CardCover(CardCoverColor.Blue, CardCoverSize.Full);
newAdvancedCard.LabelIds = new List<string> { "LabelId1", "LabelId2" }; //Use 'TrelloClient.GetLabelsOfBoardAsync()' to find real ids
newAdvancedCard.MemberIds = new List<string> { "MemberId" }; //Use 'TrelloClient.GetMembersOfBoardAsync()' to find real Ids
newAdvancedCard.Position = 1.0m; //find other card in list to se there position and give a lower/higher value

var addedAdvancedCard = await _trelloClient.AddCardAsync(newAdvancedCard);
```

### See Also
- [`GetCardAsync`](GetCardAsync)
- [`GetCardsOnBoardAsync`](GetCardsOnBoardAsync)
- [`GetCardsOnBoardFilteredAsync`](GetCardsOnBoardFilteredAsync)
- [`GetCardsInListAsync`](GetCardsInListAsync)
- [`GetCardsForMemberAsync`](GetCardsForMemberAsync)
- [`UpdateCardAsync`](UpdateCardAsync)
- [`ArchiveCardAsync`](ArchiveCardAsync)
- [`ReOpenCardAsync`](ReOpenCardAsync)
- [`ArchiveAllCardsInListAsync`](ArchiveAllCardsInListAsync)
- [`MoveAllCardsInListAsync`](MoveAllCardsInListAsync)
- [`MoveCardToListAsync`](MoveCardToListAsync)
- [`DeleteCardAsync`](DeleteCardAsync)
- [`SetDueDateOnCardAsync`](SetDueDateOnCardAsync)
- [`SetStartDateOnCardAsync`](SetStartDateOnCardAsync)
- [`SetStartDateAndDueDateOnCardAsync`](SetStartDateAndDueDateOnCardAsync)
