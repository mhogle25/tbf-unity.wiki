# NumRandInt
NumRandInt is an object that represents a complex integer. It has 2 fields: one for a static integer value and one for a [NumRand](https://github.com/mhogle25/turnbasedengine/wiki/NumRand/#NumRand) expression.
## Fields
* `"value"` - Type: Integer, `0`
  * The static value of this object. If the `"expression"` field is also defined, this value is added to the expression's resulting value.
* `"expression"` - Type: [NumRand](https://github.com/mhogle25/turnbasedengine/wiki/NumRand/#NumRand), `""`
  * This NumRand expression represents this object's value. If `"value"` is also defined, it will be added to this field's resulting value.
# NumRand
NumRand is a string type that is parsed by the game and interpreted as a [NumRandLang](https://github.com/mhogle25/turnbasedengine/wiki/NumRand/#NumRandLang) expression.
# NumRandLang
NumRandLang is a syntax for mathematical expressions designed for generating random values. It takes heavy inspiration from [Polish mathematical notation's 'prefix notation'](https://en.wikipedia.org/wiki/Polish_notation), and is therefore recursively associative. NumRandLang is designed for calculating integer values, however floating point numbers may be used in an expression with the assumption that after each operation is executed, the operation will return the `Floor()` of its result.

## Operators
* `$`: Range operator
  * This operator will return a random integer within the range of its 2 arguments (argument 1 is inclusive while argument 2 is exclusive).
* `+`: Addition operator
  * This operator will return the sum of its 2 arguments.
* `-`: Subtraction operator
  * This operator will return the difference between its 2 arguments.
* `*`: Multiplication operator
  * This operator will return the product of its 2 arguments. This operator can be used to divide by passing a floating point number as one of its arguments (ex. `* 5 0.5` is the same as 5 divided by 2 and will resolve to `2`).

## Macros
There are a few set defined macros that can be used in NumRandLang. These macros represent numerical values from the game's system.
* Macros from [CharacterStatsProperty](https://github.com/mhogle25/turnbasedengine/wiki/CharacterStatsProperty)
  * `Speed`: This represents the Speed property of the source character of this expression.
  * `Attack`: This represents the Attack property of the source character of this expression.
  * `Defense`: This represents the Defense property of the source character of this expression.
  * `Focus`: This represents the Focus property of the source character of this expression.
  * `Luck`: This represents the Luck property of the source character of this expression.
  * `MaxHealth`: This represents the MaxHealth property of the source character of this expression.
  * `MaxStamina`: This represents the MaxStamina property of the source character of this expression.