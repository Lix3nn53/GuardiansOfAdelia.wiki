Actions are triggered on quest events like accept, complete and turn-in.
Guide to task sections used in quest configs. A quest is completed when all of its tasks are completed.
## Configuration Guide
```yml
actionType: (String)
full list -> https://github.com/Lix3nn53/GuardiansOfAdelia/tree/master/src/main/java/io/github/lix3nn53/guardiansofadelia/quests/actions
```
Rest of the attributes you need to add here is depends on the actionType. So here is one by one configuration guide:
### ClearPotionEffectAction
```yml
potionEffectType: (String)
full list -> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
```
### FinishQuestAction
```yml
questId: (Integer)
```
### GiveItemAction
```yml
item: (ItemReference Section)
Guide on ItemReference Section => https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Configuration---Item-Reference
```
### GiveWeaponAction
```yml
gearLevel: (Integer)
Gear level of item ->
0 -> 1-9 levels
1 -> 10-19 levels
2 -> 20-29 levels
...
itemTier: (String)
one of these values -> COMMON, RARE, MYSTIC, LEGENDARY;
itemTag: (String)
Item tag
```
### InvincibleGiveAction
```yml
duration: (Integer)
Duration in ticks, 20 ticks = 1 second
```
### PotionEffectAction
```yml
potionEffectType: (String)
full list -> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
duration: (Integer)
amplifier: (Integer)
```
### SendMessageAction
```yml
message: (String)
```
### SendTitleAction
```yml
top: (String)
bottom: (String)
```
### StartQuestAction
```yml
questId: (Integer)
```
### TeleportAction
```yml
world: (String)
World of location
x: (double)
x of location
y: (double)
y of location
z: (double)
z of location
yaw: (double)
yaw of location
pitch: (double)
pitch of location
delay: (Integer)
delay before teleport
```