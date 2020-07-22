# Mechanic Components Basic
Configuration guide for basic mechanic components.

Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/mechanic
## Configuration Guide
### BuffMechanic<br/>
Works only on players
```yml
buffType: (String)
Possible values = PHYSICAL_DAMAGE, PHYSICAL_DEFENSE, MAGIC_DAMAGE, MAGIC_DEFENSE, CRIT_DAMAGE, CRIT_CHANCE
multipliers: (Double List)
List of buff multipliers(between 0 and 1) according to skill level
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

### DelayMechanic<br/>
Wait before executing child components
```yml
ticks: (Integer)
How long to wait in ticks? (20 ticks == 1 second)
```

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

### FireMechanic<br/>
Sets targets on fire
```yml
ticks: (Integer)
How long the effect lasts? (20 ticks == 1 second)
```

### HealMechanic<br/>
Heal current targets
```yml
healAmountList: (Integer List)
List of heal amounts according to skill level
healPercentList: (Double List)
List of heal percent according to skill level
```

### HologramMechanic<br/>
Create an invisible armor stand entity.
```yml
helmetType: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
customModelData: (Integer)
Custom model data in resource pack
durations: (Integer List)
How long does it last according to skill level? (20 ticks == 1 second)
displayText: (String) (Not Required)
Text to display as hologram name
save: (boolean) (Not Required)
Save entity in skill cast data to call later?
```

### HoloMessageMechanic<br/>
Message bubble that follows target
```yml
message: (String)
Message
durationTicks: (Integer)
How long the effect lasts? (20 ticks == 1 second)
```

### ImmunityMechanic<br/>
Gain immunity against a damage cause
```yml
damageCause: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html
ticks: (List Integer) (Not Required)
How long the effect lasts? (20 ticks == 1 second) If you dont enter this section, effect is permanent.
```

### ImmunityRemoveMechanic<br/>
Remove immunity against a damage cause
```yml
damageCause: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html
delay: (Integer)
Delay before removing? (20 ticks == 1 second)
```

### InvincibleMechanic<br/>
Gain immunity against all damage causes
```yml
ticks: (List Integer) (Not Required)
How long the effect lasts? (20 ticks == 1 second) If you dont enter this section, effect is permanent.
```

### InvincibleRemoveMechanic<br/>
Remove invincible
```yml
delay: (Integer)
Delay before removing? (20 ticks == 1 second)
```

### LaunchMechanic<br/>
Launch targets. If you dont want launched targets to take damage it is suggested that you use this with `ImmunityMechanic` with `FALL` as `damageCause`. To remove `ImmunityMechanic` use `LandTrigger` with `ImmunityRemoveMechanic`.
```yml
relative: (String)
Possible values = CASTER, BETWEEN, TARGET
forwardSpeedList: (Double List)
List of forward push according to skill level, negative to push backwards
upwardSpeedList: (Double List)
List of upward push according to skill level, negative to push down
rightSpeedList: (Double List)
List of right push according to skill level, negative to push left
```

### ManaMechanic<br/>
Restore mana
```yml
healAmountList: (Integer List)
List of heal amounts according to skill level
healPercentList: (Double List)
List of heal percent according to skill level
```

### MessageMechanic<br/>
Send chat message
```yml
message: (String)
msg
```

### PotionEffectMechanic<br/>
Add potion effect to targets
```yml
potionEffectType: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
tickList: (Integer List)
List of duration according to skill level (20 ticks == 1 second)
amplifierList: (Integer List)
List of amplifier according to skill level
```

### PushMechanic<br/>
Push current targets
```yml
pushType: (String)
Possible values = FIXED, INVERSE, SCALED
speedList: (Double List)
List of push speed according to skill level
centerSelf: (Boolean)
Center self or first target in target list?
```

### SoundMechanic<br/>
Play sound at target locations
```yml
goaSound: (String)
Possible values = https://github.com/Lix3nn53/GuardiansOfAdelia/blob/master/src/main/java/io/github/lix3nn53/guardiansofadelia/sounds/GoaSound.java
```

### TauntMechanic<br/>
Taunt current targets, does not work on players.
```yml
No options
```

### WarpMechanic<br/>
Teleport
```yml
throughWalls: (boolean)
Teleport through walls?
forwardList: (Double List)
List of forward according to skill level, negative to teleport backwards
upwardList: (Double List)
List of upward according to skill level, negative to teleport down
rightList: (Double List)
List of right according to skill level, negative to teleport left
```

### WarpTargetMechanic<br/>
Teleport to an entity. If both values are true, targets replace locations with caster.
```yml
toTarget: (Boolean)
Teleport caster to first target in target list?
toCaster: (Boolean)
Teleport targets to caster
```

## Status Effect Mechanics<br/>

### DisarmMechanic<br/>
Targets cant deal damage with normal attacks
```yml
durations: (Integer List)
List of durations according to skill level in ticks (20 ticks = 1 second)
```

### RootMechanic<br/>
Targets cant move
```yml
durations: (Integer List)
List of durations according to skill level in ticks (20 ticks = 1 second)
lockY: (boolean)
Disable jumping for players
```

### SilenceMechanic<br/>
Targets cant use skills
```yml
durations: (Integer List)
List of durations according to skill level in ticks (20 ticks = 1 second)
```