This is the Main Client to communicate with the Trello API (aka everything is done via this)

## Creating a new TrelloClient
In order to instantiate the client you need to provide:
- `ApiKey` (Required)
- `Token` (Required)
- [`Options`](TrelloClientOptions) (Optional)
- `HttpClient` (Optional)

**Example**
```cs
TrelloClient client = new TrelloClient("APIKey", "TOKEN");
```

## Features of the API

### Action Features

| Method | Description | Trello API Reference
|:---|:---|:---|
| [GetActionsOfBoardAsync](GetActionsOfBoardAsync) | Get the most recent Actions (Changelog Events) of a board |
| [GetActionsOnCardAsync](GetActionsOnCardAsync) | Get the most recent Actions (Changelog Events) on a Card |
|   |   |

### Attachment Features

### Board Features

### Card Features

### Checklist Features

### Comments Features

### Cover Features

### Custom Field Features

### Generic Features

### Label Features

### List Features

### Member Features

### Membership Features

### Organization Features

### Sticker Features

### Wehook Features