# Mechanic Components Advanced
Configuration guide for advanced mechanic components.

Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/mechanic
## Configuration Guide
## Flags
Flags are keywords that stored in an entity. You can store flags in caster or target and check them later to do other stuff.
### FlagSetMechanic<br/>
Stores a flag in target entity.
```yml
key: (String)
Key of the flag.
isUniqueCast: (Boolean)
Is key unique to this skill cast or not? Flags are not unique to caster so 2 casters can store same key with same skill cast number in one target entity.
ticks: (Integer List) (Not Required)
Infinite if not defined. How long does it last according to skill level? (20 ticks == 1 second)
```

### FlagRemoveMechanic<br/>
Removes a flag from target.
```yml
key: (String)
Key of the flag.
isUniqueCast: (Boolean)
Is key unique to this skill cast or not? Flags are not unique to caster so 2 casters can store same key with same skill cast number in one target entity.
```

### FlagCondition
https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Skill-Condition-Components#flagcondition

## Values
Values are just like flags but with an extra feature, they are not just keys like flags, they are keys and values. You can store a key and value to a target and check for the key and its value later.
### ValueSetMechanic<br/>
Stores a key-value pair in a target. Overrides old value if exists.
```yml
key: (String)
Key of the value.
value: (Integer)
Value of the value.
```

### ValueAddMechanic<br/>
Adds to value of key-value pair stored in a target. Creates new key-value if key does not exist in entity.
```yml
key: (String)
Key of the value.
valueToAdd: (Boolean)
Value to add to value of value.
```

### ValueCondition
https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Skill-Condition-Components#valuecondition

## Other
Other advanced mechanic components.

### SpawnEntityMechanic<br/>
Spawn entity.
```yml
adeliaEntityList: (String List)
List of entity types to spawn.
Possible values = While creating an entity in configs you determine a key. This is where you use those keys.
amountPerSpawn: (Integer)
Amount of entity to spawn for each entity type.
durations: (Integer List) (Not Required)
If you dont enter this section, entities are permanent. How long does entities stay alive according to skill level? (20 ticks == 1 second)
save: (Boolean)
Save entities according to cast number in caster?
```

### RemoveSavedEntities<br/>
Some skill components can create entities and save them according to skill cast number in casters. This mechanic removes all saved entities.
```yml
No options
```

### RepeatMechanic<br/>
Repeat execution child components in periods.
```yml
repetitions: (Integer List) 
How many repetitions according to skill level? (20 ticks == 1 second)
period: (Integer)
Time between repetitions in ticks. (20 ticks == 1 second)
```

### RepeatCancelMechanic<br/>
Some skill components can start repeating tasks which are stored according to skill cast number in casters. This mechanics cancels all stored repeating tasks.
```yml
No options
```

