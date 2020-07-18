# Trigger Components
Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/trigger
## Configuration Guide
### InitializeTrigger<br/>
Must be first component. Casts the skill on skill learn or skill level up, useful for creating passive skills.<br/>
```yml
No options
```

### LandTrigger<br/>
Executes child components on land, works only for players.<br/>
```yml
No options
```

### MagicAttackTrigger<br/>
Executes child components on dealing magic damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### MeleeAttackTrigger<br/>
Executes child components on dealing melee damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### RangedAttackTrigger<br/>
Executes child components on dealing ranged damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### TookMagicalDamageTrigger<br/>
Executes child components on taking magical damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### TookMeleeDamageTrigger<br/>
Executes child components on taking melee damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### TookPhysicalDamageTrigger<br/>
Executes child components on taking melee or ranged damage, works only for players.<br/>
```yml
cooldowns: (Integer List)
List of cooldowns according to skill level
```

### AddPiercingToArrowShootFromCrossbowTrigger<br/>
Makes arrow shot from crossbow pierce targets.<br/>
```yml
piercingLevels: (Integer List)
List of piercing levels according to skill level (how many targets arrow can pierce)
```