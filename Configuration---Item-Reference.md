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
### Armor
```yml
armorSlot: (enum)
one of -> HELMET,CHESTPLATE,LEGGINGS,BOOTS;
armorGearType: (enum)
one of -> EARTH_ARMOR,FIRE_ARMOR,LIGHTNING_ARMOR,WATER_ARMOR,WIND_ARMOR;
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
### Shield
```yml
shieldGearType: (enum)
one of -> BUCKLER,SHIELD;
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
### Passive
```yml
rpgSlotType: (enum)
one of -> PARROT,EARRING,NECKLACE,GLOVE,RING,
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
### Egg
```yml
petType: (enum)
one of -> Companion,Mount
gearLevel: (Integer)
Gear level of item ->
0 -> 1-9 levels
1 -> 10-19 levels
2 -> 20-29 levels
```
### Consumable
```yml
consumable: (enum)
one of -> BUFF_PHYSICAL_DAMAGE,BUFF_PHYSICAL_DEFENSE,BUFF_MAGICAL_DAMAGE,BUFF_MAGICAL_DEFENSE,
    POTION_INSTANT_HEALTH,POTION_INSTANT_MANA,POTION_INSTANT_HYBRID,POTION_REGENERATION_HEALTH;
skillLevel: (Integer)
Skill level of item effect
uses: (Integer)
Uses before item gets destroyed
```
### TeleportScroll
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
name: (String)
reqLevel: (Integer)
amount: (Integer)
```
### Basic
This type of items has no utility or stats.
```yml
material: (String)
one of -> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
name: (String)
Item name
lore: (String List)
Item lore
customModelData: (Integer) (not required)
```