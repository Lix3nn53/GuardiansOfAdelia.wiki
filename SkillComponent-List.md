# Condition Components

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