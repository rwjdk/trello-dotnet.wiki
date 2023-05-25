[Back to Card Features](https://github.com/rwjdk/TrelloDotNet/wiki/TrelloClient#card-features)

Archive (Close) a Card

## Signature
```cs
/// <summary>
/// Archive (Close) a Card
/// </summary>
/// <param name="cardId">The id of card that should be archived</param>
/// <param name="cancellationToken">Cancellation Token</param>
/// <returns>The Archived Card</returns>
public async Task<Card> ArchiveCardAsync(string cardId, CancellationToken cancellationToken = default) {...}
```
### Examples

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

var addedAdvancedCard = await _trelloClient.AddCardAsync(newAdvancedCard);```