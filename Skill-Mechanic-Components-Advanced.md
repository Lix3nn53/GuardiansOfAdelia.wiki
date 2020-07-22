# Mechanic Components Advanced
Configuration guide for advanced mechanic components.

Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/mechanic
## Configuration Guide
### DisguiseMechanic<br/>
Disguise a target, usually used with `disarm` and `silence` mechanics.
```yml
disguiseType: (String)
Possible values = https://github.com/libraryaddict/LibsDisguises/blob/master/src/main/java/me/libraryaddict/disguise/disguisetypes/DisguiseType.java
isAdult: (Boolean)
is adult?
ticks: (Integer List)
How long does it last according to skill level? (20 ticks == 1 second)
```

### DamageMechanic<br/>
Deal damage to current targets
```yml
damageType: (String)
Possible values = MAGIC, MELEE, RANGED
damageList: (Double List)
List of damages according to skill level
```
