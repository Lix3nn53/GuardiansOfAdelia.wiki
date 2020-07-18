# Target Components
Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/target
## Configuration Guide
### AreaTarget<br/>
Sets skills' target list as nearby targets.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
radiusList: (Double List)
List of radiuses according to skill level
```

### ConeTarget<br/>
Like area target but limited angle.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
angleList: (Double List)
List of angles according to skill level
rangeList: (Double List)
List of ranges according to skill level
```

### FilterCurrentTargets<br/>
Instead of setting a new target list like most target components, effects current targets.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
```

### LocationTarget<br/>
Creates a invisible target at target block and sets it as skills' target list.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
ranges: (Integer List)
Max range according to skill level
```

### SelfTarget<br/>
Sets skills' target list as caster.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
```

### SingleTarget<br/>
Sets skills' target list as a single target caster is looking at.<br/>
```yml
allies: (Boolean)
Include allies?
enemy: (Boolean)
Include enemies?
self: (Boolean)
Include caster?
max: (Integer)
Max targets?
ranges: (Integer List)
Max range according to skill level.
tolerance: (double)
A good value is 4.
```