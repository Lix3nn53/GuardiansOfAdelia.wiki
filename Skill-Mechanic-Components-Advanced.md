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