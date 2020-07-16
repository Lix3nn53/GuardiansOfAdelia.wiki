# Condition Components
Link to full list of condition components: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/condition
# Configuration Guide
## DirectionCondition<br/>
Checks caster's direction to targets before executing child components.
### workWhenInFront: (Boolean)<br/>
Work when you are `in front of` or `behind` the target?

## FlagCondition<br/>
Checks targets for the flag before executing child components.
### key: (Boolean)<br/>
Key of the flag
### isSet: (Boolean)<br/>
Work when the flag is set or when the flag is not set?
### isUnique: (Boolean)<br/>
Is the flag unique to the skill cast? 