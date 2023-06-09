[Back to Automation Trigger List](Automation-Engine#triggers)

Trigger when a card is Updated (This happens in various basic events so is kind of a catch all Trigger to things happening on a card)

### Input options
- None

### Examples

```cs
var sampleTrigger = new Automation("Whenever a card in 'In Progress' list is update, make sure it have a Start-Date",
    new CardUpdatedTrigger(), // <-- Our trigger
    new List<IAutomationCondition>
    {
        new ListCondition(ListConditionConstraint.AnyOfTheseLists, "In Progress") {TreatListNameAsId = true }
    },
    new List<IAutomationAction>
    {
        new SetFieldsOnCardAction(new SetCardStartFieldValue(DateTimeOffset.UtcNow))
    });
```

### See Also
- [`CardCreatedTrigger`](CardCreatedTrigger)
- [`CardEmailedTrigger`](CardEmailedTrigger)
- [`CardMovedAwayFromListTrigger`](CardMovedAwayFromListTrigger)
- [`CardMovedToBoardTrigger`](CardMovedToBoardTrigger)
- [`CardMovedToListTrigger`](CardMovedToListTrigger)
- [`CheckItemStateUpdatedOnCardTrigger`](CheckItemStateUpdatedOnCardTrigger)
- [`LabelAddedToCardTrigger`](LabelAddedToCardTrigger)
- [`LabelRemovedFromCardTrigger`](LabelRemovedFromCardTrigger)
- [`MemberAddedToCardTrigger`](MemberAddedToCardTrigger)
- [`MemberRemovedFromCardTrigger`](MemberRemovedFromCardTrigger)