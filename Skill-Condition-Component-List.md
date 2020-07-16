# Condition Components
Link to full list of condition components: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/condition
# Configuration Guide
## DirectionCondition<br/>
Checks caster's direction to targets before executing child components.
### workWhenInFront: (Boolean)<br/>
Work when you are `in front of` or `behind` the target?

## FlagCondition<br/>
Flags are stored in entities. They are set or not set.
Checks targets for a flag before executing child components.
### key: (Boolean)<br/>
Which key to check in entity?
### isSet: (Boolean)<br/>
Work when the flag is set or when the flag is not set?
### isUnique: (Boolean)<br/>
Is the flag unique to the skill cast? 

## HealthCondition<br/>
Checks targets for health before executing child components.
### minPercent: (Double between 0 and 1)<br/>
Lower limit
### maxPercent: (Double between 0 and 1)<br/>
Upper limit

## ValueCondition<br/>
Values are stored in entities. They are stored in entity in string(key)-integer(value) pairs.
Checks targets for a value before executing child components.
### key: (String)<br/>
Which key to check in entity?
### minValue: (Integer)<br/>
Lower limit
### maxValue: (Integer)<br/>
Upper limit

## NearbyEntityCondition<br/>
Checks if there is a nearby entity before executing child components.
### entityType: (String)<br/>
Possible values: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html
### displayNameContains: (String)<br/>
What to check in display name of entity
### radius: (double)<br/>
Check radius
### mustExist: (Boolean)<br/>
Work when nearby entity exists or work then it does not exist?