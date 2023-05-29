[Back to Action Features](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#action-features)

Get the most recent Actions (Changelog Events) of a board

> Tip: Use [this video](https://youtu.be/aWYEg1wPVYY) to find the Id of a Board

## Signature
```cs
/// <summary>
/// Get the most recent Actions (Changelog Events) of a board
/// </summary>
/// <param name="boardId">The Id of the Board</param>
/// <param name="filter">A set of event-types to filter by (You can see a list of event in TrelloDotNet.Model.Webhook.WebhookActionTypes)</param>
/// <param name="limit">How many recent events to get back; Default 50, Max 1000</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>List of most Recent Trello Actions</returns>
public async Task<List<TrelloAction>> GetActionsOfBoardAsync(string boardId, List<string> filter = null, int limit = 50, CancellationToken cancellationToken = default) {...}
```
### Examples

```cs
var boardId = "63c939a5cea0cb006dc9e88b";

//Get last 50 actions of the board
List<TrelloAction> last50ActionsOfBoard = await _trelloClient.GetActionsOfBoardAsync(boardId);

//Get last 200 actions of the board
List<TrelloAction> last200ActionsOfBoard = await _trelloClient.GetActionsOfBoardAsync(boardId, limit: 200);

//Get last 100 actions of type 'updateCard' and 'addLabelToCard'
var filter = new List<string>
{
    TrelloDotNet.Model.Webhook.WebhookActionTypes.UpdateCard,
    TrelloDotNet.Model.Webhook.WebhookActionTypes.AddLabelToCard    
};
List<TrelloAction> last100ActionsOfBoardOfSpecificTypes = await _trelloClient.GetActionsOfBoardAsync(boardId, filter, limit: 100);
```
### See Also
- [`GetActionsOnCardAsync`](GetActionsOnCardAsync)
- [`GetActionsForListAsync`](GetActionsForListAsync)
- [`GetActionsForMemberAsync`](GetActionsForMemberAsync)
- [`GetActionsForOrganizationsAsync`](GetActionsForOrganizationsAsync)

[`Actions`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#action-features) 
[`Attachments`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#attachment-features) 
[`Boards`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#board-features) 
[`Cards`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#card-features) 
[`Checklist`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#checklist-features)
[`Comments`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#comments-features)
[`Covers`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#cover-features)
[`Custom Fields`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#custom-field-features)
[`Generic`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#generic-features)
[`Labels`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#label-features)
[`Lists`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#list-features)
[`Members`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#member-features)
[`Memberships`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#membership-features)
[`Organisations`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#organization-features)
[`Stickers`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#sticker-features)
[`Webhooks`](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#wehook-features)