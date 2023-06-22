[Back to Card Features](TrelloClient#card-features)

Get all open cards on un-archived lists on a board

## Signature
```cs
/// <summary>
/// Get all open cards on un-archived lists on a board
/// </summary>
/// <param name="boardId">Id of the Board (in its long or short version)</param>
/// <param name="cancellationToken">CancellationToken</param>
/// <returns>List of Cards</returns>
public async Task<List<Card>> GetCardsOnBoardAsync(string boardId, CancellationToken cancellationToken = default) {...}
```
### Examples

- [E-Learning video](https://youtu.be/ucFGNB1R9Ic)

```cs
string boardId = "63c939a5cea0cb006dc9e88b";
List<Card> cardsOnBoardAsync = await _trelloClient.GetCardsOnBoardAsync(boardId);
```

### See Also
- [`AddCardAsync`](AddCardAsync)
- [`GetCardAsync`](GetCardAsync)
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
