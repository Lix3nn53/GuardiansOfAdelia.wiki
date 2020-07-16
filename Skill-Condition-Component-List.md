# Condition Components
Link to full list of condition components: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/condition
## Configuration Guide
### DirectionCondition<br/>
Checks caster's direction to targets before executing child components.<br/>
```yml
workWhenInFront: (Boolean)
Work when you are `in front of` or `behind` the target?
```
<br/>

### FlagCondition<br/>
Flags are stored in entities. They are set or not set.
Checks targets for a flag before executing child components.
```yml
key: (Boolean)
Which key to check in entity?
isSet: (Boolean)
Work when the flag is set or when the flag is not set?
isUnique: (Boolean)
Is the flag unique to the skill cast? 
```

### HealthCondition<br/>
Checks targets for health before executing child components.
```yml
minPercent: (Double between 0 and 1)
Lower limit
maxPercent: (Double between 0 and 1)
Upper limit
```

### ValueCondition<br/>
Values are stored in entities. They are stored in entity in string(key)-integer(value) pairs.
Checks targets for a value before executing child components.
```yml
key: (String)
Which key to check in entity?
minValue: (Integer)
Lower limit
maxValue: (Integer)
Upper limit
```
### NearbyEntityCondition<br/>
Checks if there is a nearby entity before executing child components.
```yml
entityType: (String)
Possible values => https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
displayNameContains: (String)
What to check in display name of entity
radius: (double)
Check radius
mustExist: (Boolean)
Work when nearby entity exists or work then it does not exist?
```