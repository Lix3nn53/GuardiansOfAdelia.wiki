Guide to task sections used in quest configs. A quest is completed when all of its tasks are completed.
## Configuration Guide
```yml
taskType: (String)
full list: https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/quests/task
```
Rest of the attributes you need to add here is depends on the taskType. So here is one by one configuration guide:
### TaskCollect
```yml
keyOfMobsItemDropsFrom: (String List)
Key of the mobs that will drop quest items
chance: (Double)
Chance to drop on mob death
questNoOfItem: (Integer)
Currently quest items are hardcoded. So they are prebuilt items, you can choose them by writing their item no in this section.
amountNeeded: (Integer)
Amount of items needed to finish this task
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