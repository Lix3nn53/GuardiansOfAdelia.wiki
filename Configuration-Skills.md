Skills are used for skill set of classes and mobs. 

Skills are created by combining SkillComponents. There are 4 types of SkillComponents:
- Condition: Decides whether child components are executed or stopped, based on the outcome of a condition.
- Mechanic: 
- Target: Adds new targets to list of targets.
- Trigger: Listens an action and executes its child components on that action.

I will explain how it works through an example skill, Fireball:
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
And here is the execution order for this Fireball example: <br/>
![fireball](https://i.imgur.com/iFpQb4s.png)
Explanation: