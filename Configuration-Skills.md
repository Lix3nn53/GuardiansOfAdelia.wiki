Skills are used for skill set of classes and mobs. 

Skills are created by combining SkillComponents. There are 4 types of SkillComponents:
- Condition: Decides whether child components are executed or stopped, based on the outcome of a condition.
- Mechanic: 
- Target: Adds new targets to list of targets.
- Trigger: Listens an action and executes its child components on that action.

## Examples
### Fireball
```yml
componentType: "SelfTarget"
child1:
  componentType: "ProjectileMechanic"
  projectileClass: "Fireball"
  spreadType: "CONE"
  speed: 1.9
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
  child1:
    componentType: "AreaTarget"
    allies: false
    enemy: true
    self: false
    max: 10
    radiusList:
      - 2.5
      - 2.75
      - 3
      - 3.25
      - 3.5
      - 4
    child1:
      componentType: "DamageMechanic"
      damageType: "MAGIC"
      damageList:
        - 20
        - 50
        - 200
        - 325
        - 450
        - 720
child2:
  componentType: "SoundMechanic"
  goaSound: "SKILL_FIRE_SLASH"
```
And here is the execution order for Fireball example: <br/>
![fireball](https://i.imgur.com/iFpQb4s.png) <br/>
Explanation:
- We start with a SelfTarget because we want to fire the projectile from caster. 
- Then we fire a projectile(child1) and play skill cast sound effect(child2). 
- Since the `mustHitToWork` section is true child components of the ProjectileMechanic gets executed only if the projectile hits a target. 
- The only child of the ProjectileMechanic is the AreaTarget which sets current targets of skill as enemies around the location of projectile hit.
- The only child of the AreaTarget is the DamageMechanic which deals damage to the current targets.

### Soul Swipe
```yml
componentType: "SelfTarget"
child1:
  componentType: "AreaTarget"
  allies: false
  enemy: true
  self: false
  max: 10
  radiusList:
    - 4.5
    - 4.75
    - 5
    - 5.25
    - 5.5
    - 6
  child1:
    componentType: "DamageMechanic"
    damageType: "MAGIC"
    damageList:
      - 20
      - 50
      - 200
      - 325
      - 450
      - 720
  child2:
    componentType: "SelfTarget"
    child1:
      componentType: "HealMechanic"
      healAmountList: 
        - 0
        - 0
        - 0
        - 0
        - 0
        - 0
      healPercentList:
        - 3
        - 5
        - 7
        - 8
        - 11
        - 15
  child3:
    componentType: "SoundMechanic"
    goaSound: "SKILL_VOID_SIGNAL"
  child4:
    componentType: "ParticleMechanic"
    type: "REDSTONE"
    radius: 2.4
    amount: 9
    upward: 0.5
    dustColor: 1048619
    dustSize: 2
    particleArrangement: "SPHERE"
```

And here is the execution order for Soul Swipe example: <br/>
![SoulSwipe](https://i.imgur.com/q4mVAlU.png) <br/>
Explanation:
- We start with a SelfTarget because we want center of child AreaTarget to be caster. 
- Then we use an AreaTarget to target nearby enemies. We override the current target list(SelftTarget(caster)) and pass new list to child components. Child components will be executed for each nearby enemy.
- Child 1 of AreaTarget is DamageMechanic which deals damage to targets.
- Child 2 of AreaTarget is SelfTarget with HealMechanic. We override the current target list(AreaTarget(enemies)) and pass new list to child components. Child components(HealMechanic) will be executed for caster.
- Child 3 of AreaTarget is SoundMechanic which plays sound at each target.
- Child 4 of AreaTarget is Particlemechanic which plays particle at each target.