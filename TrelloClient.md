This is the Main Client to communicate with the Trello API (aka everything is done via this)

## Creating a new TrelloClient
In order to instantiate the client you need to provide:
- `ApiKey` (Required)
- `Token` (Required)
- [`Options`](TrelloClientOptions) (Optional)
- `HttpClient` (Optional)

### Example
```cs
TrelloClient client = new TrelloClient("APIKey", "TOKEN");
```
