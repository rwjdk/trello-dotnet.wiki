[Back to Card Features](TrelloClient#card-features)

Get the cards on board based on their status regardless if they are on archived lists

## Signature
```cs
/// <summary>
/// Get the cards on board based on their status regardless if they are on archived lists
/// </summary>
/// <param name="boardId">Id of the Board (in its long or short version)</param>
/// <param name="filter">The Selected Filter</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>List of Cards</returns>
public async Task<List<Card>> GetCardsOnBoardFilteredAsync(string boardId, CardsFilter filter, CancellationToken cancellationToken = default) {...}
```
### Examples

- [E-Learning video](https://youtu.be/ucFGNB1R9Ic)

```cs
string boardId = "63c939a5cea0cb006dc9e88b";
var cardsOnBoardFiltered = await TrelloClient.GetCardsOnBoardFilteredAsync(boardId, CardsFilter.All);

var cardsOnBoardFilteredOnlyOpen = await TrelloClient.GetCardsOnBoardFilteredAsync(boardId, CardsFilter.Open);

var cardsOnBoardFilteredOnlyClosed = await TrelloClient.GetCardsOnBoardFilteredAsync(boardId, CardsFilter.Closed);
```

### See Also
- [`AddCardAsync`](AddCardAsync)
- [`GetCardAsync`](GetCardAsync)
- [`GetCardsOnBoardAsync`](GetCardsOnBoardAsync)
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
