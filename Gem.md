# Gems
A Gem is a Utility [Entity](https://github.com/mhogle25/turnbasedengine/wiki/Entity) that can be used by a [GameAction](https://github.com/mhogle25/turnbasedengine/wiki/GameAction). It performs mutations on the data of a [Character](https://github.com/mhogle25/turnbasedengine/wiki/Character).
## Fields
Gems are a type of entity. Below are the fields of a gem, grouped hereditarily.
### Entity Fields
* `"name"` - Type: String!
  * The name of the entity.
* `"description"` - Type: String!
  * The description of a gem is used for menus.
* `"auras"` - Type: [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura)[], `[ ]`
  * The auras of this entity. See [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura) for more information

### Gem Fields
* `"spriteID"` - Type: String!
  * The sprite ID determines the [sprite family](https://github.com/mhogle25/turnbasedengine/wiki/Utility-Entity-Sprite-Families) of this gem.
* `"alignment"` - Type: [CombatAlignment](https://github.com/mhogle25/turnbasedengine/wiki/CombatAlignment), `null`
  * The alignment of the gem is used for combat AI calculations. It describes how offensive or defensive this gem is. By default, the combat alignment of a gem will be calculated logically based on its action properties. This field acts as an override for that logic, allowing the creator of the gem to bypass that calculation and give a gem a fixed alignment.
* `"successRate"` - Type: [SuccessRate](https://github.com/mhogle25/turnbasedengine/wiki/SuccessRate), `100`
  * The percent chance this gem has to succeed when used. This value is additionally affected by the source character's Luck.
#### Numeric Action Fields
These fields are actions that the gem will perform when used. Numeric calculations will always result in a value that is at least `1` (if the result of the calculation is `0` or less, it will become `1`).
* `"damage"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much damage this gem will deal to a character when used. Damage is reduced by the target character's Defense and has a chance to be treated as `"criticalDamage"`, determined by the source character's [Job](https://github.com/mhogle25/turnbasedengine/wiki/Job).
* `"directDamage"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much direct damage this gem will deal to a character when used. Direct damage ignores the target character's Defense and has a chance to be treated as `"criticalDamage"`, determined by the source character's Job.
* `"psychicDamage"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much psychic damage this gem will deal to a character when used. Psychic damage is reduced by the target character's Focus and has a chance to be treated as `"criticalDamage"`, determined by the source character's Job.
* `"criticalDamage"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much critical damage this gem will deal to a character when used. Critical damage ignores the target character's Defense and is multiplied by a value determined by the source character’s Job.
* `"heal"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much Health this gem will restore to a character when used.
* `"recover"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much stamina this gem will restore to a character when used.
* `"exert"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the target character's Stamina will be reduced when this gem is used.
* `"constitutionUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"constitution"` field of the target character will be increased when the gem is used.
* `"enduranceUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"endurance"` field of the target character will be increased when the gem is used.
* `"swiftnessUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"swiftness"` field of the target character will be increased when the gem is used.
* `"strengthUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"strength"` field of the target character will be increased when the gem is used.
* `"toughnessUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"toughness"` field of the target character will be increased when the gem is used.
* `"willUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"will"` field of the target character will be increased when the gem is used.
* `"fortuneUp"` - Type: [NumericProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#NumericProperty), `null`
  * How much the `"fortune"` field of the target character will be increased when the gem is used.
#### Miscellaneous Action Fields
* `"resetHealth"` - Type: Boolean, `false`
  * If this property is true, the target character's Health will be set to their MaxHealth when this gem is used.
* `"resetStamina"` - Type: Boolean, `false`
  * If this property is true, the target character's Stamina will be set to their MaxStamina when this gem is used.
* `"statusEffect"` - Type: [StatusEffectProperty](https://github.com/mhogle25/turnbasedengine/wiki/Gem/#StatusEffectProperty), `null`
  * The referenced [StatusEffect](https://github.com/mhogle25/turnbasedengine/wiki/StatusEffect) will be applied to the target character when this gem is used. This action has a chance to fail.
## JSON Example
```
{
    "auras": 
    [
        "Generic"
    ],
    "alignment":"Offense",
    "damage":
    {
        "number":
        {
            "expression":"$ 1 3"
            "value":3
        },
        "modifiers":
        [
            "Attack"
        ]
    }
}
```
# NumericProperty
## Fields
* `"number"` - Type: [NumRandInt](https://github.com/mhogle25/turnbasedengine/wiki/NumRand/#NumRandInt)!
  * The base numeric value of the property. See [NumRandInt](https://github.com/mhogle25/turnbasedengine/wiki/NumRand/#NumRandInt) for more details.
* `"modifiers"` - Type: [CharacterStatsProperty](https://github.com/mhogle25/turnbasedengine/wiki/CharacterStatsProperty), `[ ]`
  * These values refer to the source character's [Stats Properties](https://github.com/mhogle25/turnbasedengine/wiki/Character/#Stats-Properties) which are added to the resulting value of the numeric property if listed.
# StatusEffectProperty
## Fields
* `"id"` - Type: String!
  * The ID of the status effect
* `"successRate"` - Type: [SuccessRate](https://github.com/mhogle25/turnbasedengine/wiki/SuccessRate), `100`
  * The percent chance this action has to succeed when used. This value is additionally affected by the source character's Luck.
