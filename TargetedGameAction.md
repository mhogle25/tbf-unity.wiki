TargetedGameAction is a type of [GameAction](https://github.com/mhogle25/turnbasedengine/wiki/GameAction) that describes a generic game action with a variety of targets that can be performed by a [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character) both in combat and the overworld*. More fields will be added as development progresses.

## Fields
TargetedGameAction is a type of GameAction. Below are the fields of a TargetedGameAction, grouped hereditarily.
### GameAction Fields
* `"message"` - Type: [DialogScript](https://github.com/mhogle25/turnbasedengine/wiki/DialogScript)[]!
  * The message that will be displayed when the action is run. `[I:0]` will be replaced with the name of its source character.
### TargetedGameAction Fields
* `"targetedGems"` - Type: [TargetedGem](https://github.com/mhogle25/turnbasedengine/wiki/TargetedGem)[], `[ ]`
  * The targeted gems that will be executed when the action is run.

*Starred terms are still in development