# Mechanic Components Basic
Configuration guide for projectile and particle mechanic components.

Full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/guardian/skill/component/mechanic
## Configuration Guide
### ProjectileMechanic<br/>
Launch a projectile
```yml
projectileClass: (String)
Possible values(23/07/2020) = AbstractArrow, Arrow, DragonFireball, Egg, EnderPearl, Fireball, Firework, FishHook, LargeFireball, LingeringPotion, LlamaSpit, ShulkerBullet, SizedFireball, SmallFireball, Snowball, SpectralArrow, SplashPotion, ThrowableProjectile, ThrownExpBottle, ThrownPotion, TippedArrow, Trident, WitherSkull
```

### Example single projectile skill, Poison Arrow:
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

### Example rain type projectile skill, Make It Rain.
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