TODO

## Triggers
The Automation engine has the following out-of-the-box Triggers
| Trigger | Description |
|:---|:---|
| [CardCreatedTrigger](CardCreatedTrigger) | Trigger when a card is added |
| [CardEmailedTrigger](CardEmailedTrigger) | Trigger when a card is emailed to the board |
| [CardMovedToBoardTrigger](CardMovedToBoardTrigger) | Trigger that happens when a card is moved to the board |
| [CardMovedToListTrigger](CardMovedToListTrigger) | Trigger of an event that is a Card is Moved to a List |
| [CardUpdatedTrigger](CardUpdatedTrigger) | Trigger when a card is updated |
| [LabelAddedToCardTrigger](LabelAddedToCardTrigger) | Trigger that occurs when a Card gets a new label Added |
| [LabelRemovedFromCardTrigger](LabelRemovedFromCardTrigger) | Trigger that occurs when a Card has a label removed |
| [MemberAddedToCardTrigger](MemberAddedToCardTrigger) | Trigger that occurs when a Card gets a new Member Added |
| [MemberRemovedFromCardTrigger](MemberRemovedFromCardTrigger) | Trigger that occurs when a Card has a Member removed |

_If you need other/more advanced triggers then please submit a [feature request issue](https://github.com/rwjdk/TrelloDotNet/issues) or make your own [Custom Trigger](CustomAutomationTriggers)_

## Conditions
The Automation engine has the following out-of-the-box Conditions
| Condition | Description |
|:---|:---|
| [CardCoverCondition](CardCoverCondition) | Check if a Card has a specific Cover or not |
| [CardFieldCondition](CardFieldCondition) | Check if a Card Field has a particular value |
| [ChecklistIncompleteCondition](ChecklistIncompleteCondition) | Condition that checks if a Card has a checklist with a specific name and that checklist has one or more incomplete items |
| [ChecklistNotStartedCondition](ChecklistNotStartedCondition) | Condition that checks if a Card has a checklist with a specific name and that none of the items on that list is completed (aka the Checklist has not been started) |
| [LabelCondition](LabelCondition) | Condition that checks labels on a Card is present/not present |
| [ListCondition](ListCondition) | Condition that checks if a card is on a specific list or the event involved a specific list |
| [MemberCondition](MemberCondition) | Condition that checks Members on a Card is present/not present |

_If you need other/more advanced conditions then please submit a [feature request issue](https://github.com/rwjdk/TrelloDotNet/issues) or make your own [Custom Condition](CustomAutomationConditions)_

## Actions
The Automation engine has the following out-of-the-box Actions
| Action | Description |
|:---|:---|
| [AddChecklistToCardAction](AddChecklistToCardAction) | This Automation Action adds a specific Checklist to a card if it is not already present. (This is often used for automation of 'Definition of Done') |
| [AddChecklistToCardIfLabelMatchAction](AddChecklistToCardIfLabelMatchAction) | This Automation Action adds Checklists to cards if it is not already present based on what Labels are present on the card. |
| [AddCommentToCardAction](AddCommentToCardAction) | Add a Comment to the Card |
| [AddCoverOnCardAction](AddCoverOnCardAction) | This Automation Action adds/updates a Cover on a card (This is often used to warn about something irregular on a Card, Example when it is moved to 'Done') |
| [AddStickerToCardAction](AddStickerToCardAction) | This Automation Action adds a specific Sticker to a card if it is not already present. (This is often used to warn about something irregular on a Card, Example when it is moved to 'Done') |
| [RemoveChecklistFromCardAction](RemoveChecklistFromCardAction) | This Automation Action Removes a Checklist from a Card if it is present |
| [RemoveCoverFromCardAction](RemoveCoverFromCardAction) | This Automation Action Removes a Cover from a card |
| [RemoveLabelsFromCardAction](RemoveLabelsFromCardAction) | Remove one or more Labels |
| [RemoveStickerFromCardAction](RemoveStickerFromCardAction) | This Automation Action removes a specific Sticker from a card based on imageId |
| [SetFieldsOnCardAction](SetFieldsOnCardAction) | Action to set one or more fields on a card |
| [StopProcessingFurtherAction](StopProcessingFurtherAction) | An action that will stop any further processing of automations after this one for the given Webhook Receive Request |

_If you need other/more advanced Actions then please submit a [feature request issue](https://github.com/rwjdk/TrelloDotNet/issues) or make your own [Custom Action](CustomAutomationActions)_