# Target Components
Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/target
## Configuration Guide
### AreaTarget<br/>
Sets targets of child components as nearby targets.<br/>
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