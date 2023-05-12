# TrelloDotNet
Welcome to TrelloDotNet; a modern .NET Implementation of the Trello API.

## How to get started
1. Install the '[TrelloDotNet](https://www.nuget.org/packages/TrelloDotNet)' NuGet Package (dotnet add package TrelloDotNet)
2. Retrieve your [API-Key and Token](https://youtu.be/ndLSAD3StH8)
3. Create new instance of `TrelloDotNet.TrelloClient`
4. Locate you Ids of your Boards, List, and Cards (see video [here](https://youtu.be/aWYEg1wPVYY) or at the end of this ReadMe)

## API Reference
The API consists of 3 primary features

- The [TrelloClient]() is the raw API you use to interact with the Trello API and everything below is built on
- The [AutomationEngine]() allows you to do automation based on Webhooks
- The [WebHookDataReceiver]() allows you to do custom handling (aka if you do not wish to use the [AutomationEngine]())