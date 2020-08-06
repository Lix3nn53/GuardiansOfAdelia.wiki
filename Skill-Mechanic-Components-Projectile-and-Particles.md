Configuration guide for projectile and particle mechanic components.

Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/mechanic
## Configuration Guide
### ProjectileMechanic<br/>
Launch a projectile
```yml
projectileClass: (String)
Possible values(23/07/2020) = AbstractArrow, Arrow, DragonFireball, Egg, EnderPearl, Fireball, Firework, FishHook, LargeFireball, LingeringPotion, LlamaSpit, ShulkerBullet, SizedFireball, SmallFireball, Snowball, SpectralArrow, SplashPotion, ThrowableProjectile, ThrownExpBottle, ThrownPotion, TippedArrow, Trident, WitherSkull
spreadType: (String) 
Possible values = CONE, HORIZONTAL_CONE, RAIN
speed: (double)
amountList: (Integer List)
angle: (double)
right: (double)
upward: (double)
forward: (double)
range: (double)
mustHitToWork: (boolean)
radius: (double) (rain type only)
height: (double) (rain type only)
particleType: (string) (not required)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
particleArrangement: (string) (if particleType entered)
Possible values = CIRCLE, SPHERE, HEMISPHERE
particleRadius: (double) (if particleType entered)
dustColor: (integer) (if particleType entered) (not required)
Only for REDSTONE type particles.
https://www.rapidtables.com/convert/number/hex-to-decimal.html
Examples => WHITE = 16777215, SILVER = 12632256, GRAY = 8421504, BLACK = 0, RED = 16711680, MAROON = 8388608, YELLOW = 16776960, OLIVE = 8421376, LIME = 65280, GREEN = 32768, AQUA = 65535, TEAL = 32896, BLUE = 255, NAVY = 128, FUCHSIA = 16711935, PURPLE = 8388736, ORANGE = 16753920
dustSize: (integer) (if particleType && dustColor entered)
isProjectileInvisible: (boolean) (not required)
addCasterAsFirstTargetIfHitSuccess: (boolean) (not required)
addCasterAsSecondTargetIfHitFail: (boolean) (not required)
```

### Example single projectile skill, Poison Arrow
This skill launches an arrow with green particle trail. If you are not adding a target component as child of ProjectileMechanic then you should add FilterCurrentTargets mechanic as first child.
```yml
trigger:
  componentType: "SelfTarget"
  child1:
    componentType: "ProjectileMechanic"
    projectileClass: "Arrow"
    spreadType: "CONE"
    speed: 2.7
    amountList:
      - 1
      - 1
      - 1
      - 1
      - 1
      - 1
    angle: 30
    right: 0
    upward: 1
    forward: 0
    range: 200
    mustHitToWork: true
    particleType: "REDSTONE"
    particleArrangement: "CIRCLE"
    particleRadius: 0.5
    particleAmount: 4
    isProjectileInvisible: false
    dustColor: 65280
    dustSize: 2
    child1:
      componentType: "FilterCurrentTargets"
      allies: false
      enemy: true
      self: false
      max: 20
      child1:
        componentType: "DamageMechanic"
        damageType: "RANGED"
        damageList:
          - 16
          - 40
          - 120
          - 200
          - 290
          - 480
      child2:
        componentType: "PotionEffectMechanic"
        potionEffectType: "CONFUSION"
        tickList:
          - 140
          - 150
          - 160
          - 170
          - 180
          - 200
        amplifierList:
          - 1
          - 1
          - 1
          - 2
          - 2
          - 2
  child2:
    componentType: "SoundMechanic"
    goaSound: "SKILL_POISON_ARROW"
```

### Example rain type projectile skill, Make It Rain
This skill makes arrow rain from above and repeats it accoring to skill level. The confusing thing of this skill is, there are two projectile mechanics: one is for the visuals, one is for the mechanic. The reason for that rain type projectile rarely hit any target, so we fire 12 arrows for the visuals but only one for the mechanic. Then we add AreaTarget as first child of the ProjectileMechanic with one arrow so we have properly working aoe skill.
```yml
trigger:
  componentType: "SelfTarget"
  child1:
    componentType: "LocationTarget"
    allies: false
    self: false
    enemy: true
    max: 30
    ranges:
      - 24
      - 24
      - 24
      - 24
      - 24
      - 24
    child1:
      componentType: "RepeatMechanic"
      period: 28
      repetitions:
        - 1
        - 2
        - 2
        - 3
        - 3
        - 4
      child1:
        componentType: "ProjectileMechanic"
        projectileClass: "Arrow"
        spreadType: "RAIN"
        height: 12
        radius: 8
        speed: 1
        amountList:
          - 12
          - 12
          - 12
          - 12
          - 12
          - 12
        right: 0
        upward: 0
        forward: 0
        range: 200
        mustHitToWork: true
      child2:
        componentType: "ProjectileMechanic"
        projectileClass: "Arrow"
        spreadType: "RAIN"
        height: 12
        radius: 8
        speed: 1
        amountList:
          - 1
          - 1
          - 1
          - 1
          - 1
          - 1
        right: 0
        upward: 0
        forward: 0
        range: 200
        mustHitToWork: false
        child1:
          componentType: "ParticleMechanic"
          type: "REDSTONE"
          radius: 9
          amount: 21
          upward: 1
          dustColor: 16753920
          dustSize: 2
        child2:
          componentType: "AreaTarget"
          allies: false
          enemy: true
          self: false
          max: 30
          radiusList:
            - 8
            - 8
            - 8
            - 8
            - 8
            - 8
          child1:
            componentType: "DamageMechanic"
            damageType: "RANGED"
            damageList:
              - 64
              - 160
              - 250
              - 410
              - 570
              - 900
      child3:
        componentType: "SoundMechanic"
        goaSound: "SKILL_ARROW_RAIN"
```

### ParticleMechanic<br/>
Play a particle effect.
```yml
type: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
radius: (double)
amount: (integer)
particleArrangement: (string) (not required)
Possible values = CIRCLE, SPHERE, HEMISPHERE
upward: (double) (not required)
dustColor: (integer) (not required)
Only for REDSTONE type particles.
https://www.rapidtables.com/convert/number/hex-to-decimal.html
Examples => WHITE = 16777215, SILVER = 12632256, GRAY = 8421504, BLACK = 0, RED = 16711680, MAROON = 8388608, YELLOW = 16776960, OLIVE = 8421376, LIME = 65280, GREEN = 32768, AQUA = 65535, TEAL = 32896, BLUE = 255, NAVY = 128, FUCHSIA = 16711935, PURPLE = 8388736, ORANGE = 16753920
dustSize: (integer) (required if dustColor entered)
```

### ParticleAnimationMechanic<br/>
Repeat a particle effect on target.
```yml
frequency: (integer)
repeatAmount: (Integer List)
type: (String)
Possible values = https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html
radius: (double)
amount: (integer)
particleArrangement: (string) (not required)
Possible values = CIRCLE, SPHERE, HEMISPHERE
upward: (double) (not required)
dustColor: (integer) (not required)
Only for REDSTONE type particles.
https://www.rapidtables.com/convert/number/hex-to-decimal.html
Examples => WHITE = 16777215, SILVER = 12632256, GRAY = 8421504, BLACK = 0, RED = 16711680, MAROON = 8388608, YELLOW = 16776960, OLIVE = 8421376, LIME = 65280, GREEN = 32768, AQUA = 65535, TEAL = 32896, BLUE = 255, NAVY = 128, FUCHSIA = 16711935, PURPLE = 8388736, ORANGE = 16753920
dustSize: (integer) (required if dustColor entered)
```