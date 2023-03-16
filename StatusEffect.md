A StatusEffect is an [Entity](https://github.com/mhogle25/turnbasedengine/wiki/Entity) that can be applied to a [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character). It adjusts a character's stats for as long as the status effect is applied. It also has the ability to perform [UntargetedGameActions](https://github.com/mhogle25/turnbasedengine/wiki/UntargetedGameAction) on the [Upkeep](https://github.com/mhogle25/turnbasedengine/wiki/Combat/#upkeep) and [EOT](https://github.com/mhogle25/turnbasedengine/wiki/Combat/#eot) events of combat (in the [overworld](https://github.com/mhogle25/turnbasedengine/wiki/Overworld), these events trigger simultaneously every [Tick](https://github.com/mhogle25/turnbasedengine/wiki/Overworld/#tick)*). 
## Fields
Status effects are a type of entity. Below are the fields of a status effect, grouped hereditarily.
### Entity Fields
* `"name"` - Type: String!
  * The name of the entity.
* `"description"` - Type: String!
  * This string is the verb used by the game to describe how the status effect is used. For example, when a player is given a [`burning`](https://github.com/mhogle25/turnbasedengine/wiki/StatusEffect#json-example-burning) status effect, the system will ask the player: "Who would you like to attack?"..
* `"auras"` - Type: [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura)[], `[ ]`
  * The auras of this entity. See [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura) for more information

### Status Effect Fields
* `"duration"` - Type: Integer, `-1`
  * A status effect is removed from a character when it's `"duration"` runs out. Duration is decreased every turn of combat and every tick in the overworld. If a status effect starts with a duration that is below `0`, it will persist until removed by some external effect (like a [Gem](https://github.com/mhogle25/turnbasedengine/wiki/Gem)*).
* `"singleton"` - Type: Boolean, `false`
  * If this value is set to true, there can only be one instance of this status effect on a single character.
#### Persistent Effect Modifiers
These fields all determine the amount a character's stats are changed while this status effect is equipped to them.
* `"speedModifier"` - Type: Integer, `0`
* `"attackModifier"`
* `"defenseModifier"`
* `"focusModifier"`
* `"luckModifier"`
* `"maxHealthModifier"`
* `"maxStaminaModifier"`
#### Persistent Effect Events
These fields are events that will trigger on the equipped character's turn (and in the overworld).
* `"onUpkeep"` - Type: [UntargetedGameAction](https://github.com/mhogle25/turnbasedengine/wiki/UntargetedGameAction)
* `"onEOT"`
## JSON Example: `burning`
```
{
    "name":"Burning",
    "description":"ignited",
    "auras": 
    [
        "Fire"
    ],
    "duration":3,
    "singleton":true,
    "speedModifier":0,
    "attackModifier":0,
    "defenseModifier":0,
    "focusModifier":0,
    "luckModifier":0,
    "maxHealthModifier":0,
    "maxStaminaModifier":0,
    "onEOT": 
    {
        "message":
        [
            "The flames continue to sear [I:0]'s flesh.[E]"
        ],
        "gemIDs":
        [
            "gm_basicdamage_01"
        ]
    }
}
```