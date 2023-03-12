GameAction is an abstract object that describes a generic game action that can be performed by a [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character) both in combat and the overworld*. There are currently 2 types of GameActions: [TargetedGameAction](https://github.com/mhogle25/turnbasedengine/wiki/TargetedGameAction) and [UntargetedGameAction](https://github.com/mhogle25/turnbasedengine/wiki/UntargetedGameAction). More fields will be added as development progresses.

## Fields
* `"message"` - Type: [DialogScript](https://github.com/mhogle25/turnbasedengine/wiki/DialogScript)[]!
  * The message that will be displayed when the action is run. `[I:0]` will be replaced with the name of its source character.

*Starred terms are still in development