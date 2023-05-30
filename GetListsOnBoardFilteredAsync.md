[Back to List Features](TrelloClient#list-features)

Get Lists on board based on their status

## Signature
```cs
/// <summary>
/// Get Lists on board based on their status
/// </summary>
/// <param name="boardId">Id of the Board (in its long or short version)</param>
/// <param name="filter">The Selected Filter</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>List of Cards</returns>
public async Task<List<List>> GetListsOnBoardFilteredAsync(string boardId, ListFilter filter, CancellationToken cancellationToken = default) {...}
```
### Examples

```cs
var boardId = "63c939a5cea0cb006dc9e88b";

//Get all open lists (same as 'GetListsOnBoard')
List<List> openListsOnBoard = await _trelloClient.GetListsOnBoardFilteredAsync(boardId, ListFilter.Open);

//Get all closed (aka archived) lists
List<List> closedListsOnBoard = await _trelloClient.GetListsOnBoardFilteredAsync(boardId, ListFilter.Closed);

//Get all lists regardless if they are closed or open
List<List> allListsOnBoard = await _trelloClient.GetListsOnBoardFilteredAsync(boardId, ListFilter.Closed);
```

### See Also
- [`AddListAsync`](AddListAsync)
- [`GetListAsync`](GetListAsync)
- [`GetListsOnBoardAsync`](GetListsOnBoardAsync)
- [`UpdateListAsync`](UpdateListAsync)
- [`MoveListToBoardAsync`](MoveListToBoardAsync)
- [`ArchiveListAsync`](ArchiveListAsync)
- [`ReOpenListAsync`](ReOpenListAsync)
