An item is a Utility [Entity](https://github.com/mhogle25/turnbasedengine/wiki/Entity) that characters can utilize in battle and the overworld*.
## Fields
Items are a type of entity. Below are the fields of an item, grouped hereditarily.
### Entity Fields
* `"name"` - Type: `String!`
  * The name of the entity.
* `"description"` - Type: `String!`
  * The description of the entity is used for menus.
* `"auras"` - Type: [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura)[], `[ ]`
  * The auras of this entity. See [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura) for more information

### Item Fields
* `"spriteID"` - Type: `String!`
  * The sprite ID determines the [sprite family](https://github.com/mhogle25/turnbasedengine/wiki/Utility-Entity-Sprite-Families) of this item.
* `"alignment"` - Type: [CombatAlignment](https://github.com/mhogle25/turnbasedengine/wiki/CombatAlignment), `"Neutral"`
  * The alignment of the item is used for combat AI calculations. It describes how offensive or defensive this item is.
* `"consumable"` - Type: `Boolean`, `true`
  * If this is set to false, the item will not be consumed when used.
* `"onUse"` - Type: [TargetedGameAction](https://github.com/mhogle25/turnbasedengine/wiki/TargetedGameAction)
  * The on-use event of the item. See [TargetedGameAction](https://github.com/mhogle25/turnbasedengine/wiki/TargetedGameAction) for more information.
## JSON Schema
```
{
    //The name of the entity. Type: String
    "name":"Fireball",

    //The description of this entity is used for menus. Type: String
    "description":"A small fireball that damages a single opponent and has a chance to set them on fire.",

    //The auras of this entity. Type: Aura
    "auras":
    [
        "Fire",
        "Psychic"
    ],

    //The ID of the item's sprites. Type: String
    "spriteID":"fireball_01", 

    //The Combat Alignment of the item. Type: CombatAlignment
    "alignment":"Offense",

    //If this is set to false, the item will not be consumed when used. Type: Boolean
    "consumable":true,
    
    //The On-Use Event of the item. Type: TargetedGameAction
    "onUse": 
    {
        "message":
        [
            "[I:0] cast Fireball.[E]"
        ],
        "targetedGems": 
        [
            {
                "target":"Opponent",
                "gemID":"gm_burning_01"
            }
        ]
    }
}
```

*Starred terms are still in development