Item reference section is used in multiple configs.
## Configuration Guide
```yml
itemType: (enum)
one of -> Weapon, Armor, Shield, Passive, Egg, Consumable, TeleportScroll
```
Rest of the attributes you need to add here is depends on the itemType. So here is one by one configuration guide:
### Weapon
```yml
weaponGearType: (enum)
one of -> 
//One handed Melee Weapons
  SWORD,DAGGER,
//Two handed Melee Weapons
  BATTLE_AXE,WAR_HAMMER,GREAT_SWORD,
//Ranged + Melee weapons
  SPEAR,
//Ranged Weapons
  BOW,CROSSBOW,
//Magic Weapons
  STAFF,WAND;
chance: (Double)
Chance to drop on mob death
gearLevel: (Integer)
Gear level of item ->
0 -> 1-9 levels
1 -> 10-19 levels
2 -> 20-29 levels
itemIndex: (Integer)
There can be multiple of same weapon type at one gearLevel. So you need choose index in this case.
itemTier: (String)
one of these values -> COMMON, RARE, MYSTIC, LEGENDARY;
itemTag: (String)
Item tag
```
### TaskDealDamage
```yml
mobKey: (String)
Unlike TaskCollect there is only one mob.
damageNeeded: (Integer)
Amount of damage to deal to complete this task
```
### TaskGathering
```yml
ingredientIndex: (Integer)
Index of the ingredient(stored in configs) to collect
amountNeeded: (Integer)
Amount of ingredient needed to finish this task
```
### TaskGift
```yml
mobKey: (String)
Mob to give items to
item: (ItemReference Section)
Guide on ItemReference Section => https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Configuration---Item-Reference
amountNeeded: (Integer)
Amount of items to gift to finish this task
```
### TaskInteract
```yml
npcId: (Integer)
ID of NPC to left click, stored in the citizens config.
```
### TaskKill
```yml
mobKey: (String)
Unlike TaskCollect there is only one mob.
amountNeeded: (Integer)
Amount of kills to finish this task
```
### TaskReach
```yml
world: (String)
World of location
x: (double)
x of location
y: (double)
y of location
z: (double)
z of location
blockMaterial: (String)
Material of the block player needs to right click to finish this task. (Maybe change to detect by move?)
```
# Example
```yml
task1:
  taskType: "TaskKill"
  mobKey: "TUTORIAL_1"
  amountNeeded: 5
task2:
  taskType: "TaskDealDamage"
  mobKey: "TUTORIAL_BOSS"
  damageNeeded: 200
```