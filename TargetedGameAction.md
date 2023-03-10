TargetedGameAction is an object that describes a generic game action with a variety of targets that can be performed both in combat and the overworld*. More fields will be added as development progresses.

## Fields
* `"message"` - Type: [DialogScript](https://github.com/mhogle25/turnbasedengine/wiki/DialogScript)[]!
  * The message that will be displayed when the action is run. `[I:0]` will be replaced with the name of its source [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character).
* `"targetedGems"` - Type: [TargetedGem](https://github.com/mhogle25/turnbasedengine/wiki/TargetedGem)[], `[ ]`
  * The targeted gems that will be executed when the action is run.

*Starred terms are still in development