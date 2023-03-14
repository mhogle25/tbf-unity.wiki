UntargetedGameAction is a type of [GameAction](https://github.com/mhogle25/turnbasedengine/wiki/GameAction) that describes a generic game action that can be performed by a [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character) both in combat and the overworld*. It's target is always the same character as it's source. More fields will be added as development progresses.

## Fields
UnargetedGameAction is a type of GameAction. Below are the fields of an UnargetedGameAction, grouped hereditarily.
### GameAction Fields
* `"message"` - Type: [DialogScript](https://github.com/mhogle25/turnbasedengine/wiki/DialogScript)[]!
  * The message that will be displayed when the action is run. `[I:0]` will be replaced with the name of its source character.
### UntargetedGameAction Fields
* `"gems"` - Type: [Gem](https://github.com/mhogle25/turnbasedengine/wiki/Gem)[], `[ ]`
  * The gems that will be executed when the action is run.

*Starred terms are still in development