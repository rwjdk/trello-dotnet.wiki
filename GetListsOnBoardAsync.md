[Back to List Features](TrelloClient#list-features)

Get Lists (Columns) on a Board

## Signature
```cs
/// <summary>
/// Get Lists (Columns) on a Board
/// </summary>
/// <param name="boardId">Id of the Board (in its long or short version)</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>List of Lists (Columns)</returns>
public async Task<List<List>> GetListsOnBoardAsync(string boardId, CancellationToken cancellationToken = default) {...}
```
### Examples
```cs
var boardId = "63c939a5cea0cb006dc9e88b";
            
//Get all open (visible lists on a board)
List<List> listsOnBoard = await _trelloClient.GetListsOnBoardAsync(boardId);
```

### See Also
- [`AddListAsync`](AddListAsync)
- [`GetListAsync`](GetListAsync)
- [`GetListsOnBoardFilteredAsync`](GetListsOnBoardFilteredAsync)
- [`UpdateListAsync`](UpdateListAsync)
- [`MoveListToBoardAsync`](MoveListToBoardAsync)
- [`ArchiveListAsync`](ArchiveListAsync)
- [`ReOpenListAsync`](ReOpenListAsync)
