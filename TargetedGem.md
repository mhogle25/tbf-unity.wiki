TargetedGem describes an object that encapsulates a [Gem](https://github.com/mhogle25/turnbasedengine/wiki/Gem) for the purposes of handling its targeting information.
## Fields
* `"target"` - Type: [CharacterTarget](https://github.com/mhogle25/turnbasedengine/wiki/CharacterTarget)!
  * The permitted targets of this object.
* `"description"` - Type: String, `"target"`
  * This string is the verb used by the game to describe how the gem is being used. For example, when a player is choosing targets for this gem, if the description is set to the value `"attack"`, the targeting system will ask the player: "Who would you like to attack?".
* `"gemID"` - Type: String!
  * The ID of the encapsulated gem.