An Entity is an abstract object that can be loaded into the game through JSON data files. Currently there are 6 types of entities: Characters, Equipments, [Items](https://github.com/mhogle25/turnbasedengine/wiki/Item), [Gems](https://github.com/mhogle25/turnbasedengine/wiki/Gem), Jobs, and [StatusEffects](https://github.com/mhogle25/turnbasedengine/wiki/StatusEffect). All entities have an ID that is determined by their filename (excluding file extension).

## Fields
These are the fields that all entities contain in their JSON schemas.
* `"name"` - Type: String!
  * The name of the entity.
* `"description"` - Type: String!
  * The description of the entity. This field has different uses depending on the entity type.
* `"auras"` - Type: [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura)[], `[ ]`
  * The auras of this entity. See [Aura](https://github.com/mhogle25/turnbasedengine/wiki/Aura) for more information.