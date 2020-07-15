A class is the primary adventuring style of a player character which determines the type of weapons and armor it can use, as well as what skills it will gain throughout its adventures.

Here is an example class configuration file without skills since skill configuration is another topic:

```yml
color: "DARK_PURPLE"
description:
  - "Due to their incredible speed and agility,"
  - "Rogues are an expert at dealing"
  - "damage in a short amount of time!"
classIconCustomModelData: 11
attributeTierFire: 5
attributeTierWater: 3
attributeTierEarth: 6
attributeTierLightning: 1
attributeTierWind: 1
weaponGearTypes:
  - "DAGGER"
  - "SWORD"
  - "BOW"
  - "CROSSBOW"
armorGearTypes:
  - "WIND_ARMOR"
  - "FIRE_ARMOR"
shieldGearTypes:
  - "BUCKLER"
hasDefaultOffhand: true
isDefaultOffhandWeapon: true
skillOne:
  name: "Poison Arrow"
  customModelData: 27
  description:
    - "Shoot an arrow that poisons target"
  manaCosts:
    - 5
    - 7
    - 9
    - 11
    - 13
    - 15
  cooldowns:
    - 16
    - 16
    - 16
    - 16
    - 16
    - 16
  trigger:
skillTwo:
skillThree:
skillPassive:
skillUltimate:
```
## Breaking down the options

### 1. color: (String)<br/>
In which color the class name is displayed. 

### 2. description: (String List)<br/>
Description to display at GUIs. 

### 3. classIconCustomModelData: (Integer)<br/>
Class icons are stored in STONE_PICKAXE in GoA resource pack via CustomModelData. Which CustomModelData stores the icon for this class?

### 4. attributeTier + [Fire, Water, Earth, Lightning, Wind]: (Integer)<br/>
Affects the attribute bonus gained by level.

### 5. weaponGearTypes: (String List)<br/>
List of weapon types class can use. First one is the default. <br/><br/>
<b>Values:</b> SWORD, DAGGER, BATTLE_AXE, WAR_HAMMER, GREAT_SWORD, SPEAR, BOW, CROSSBOW, STAFF, WAND;

### 6. armorGearTypes: (String List)<br/>
List of armor types class can use. First one is the default. <br/><br/>
<b>Values:</b> EARTH_ARMOR, FIRE_ARMOR, LIGHTNING_ARMOR, WATER_ARMOR, WIND_ARMOR;

### 7. shieldGearTypes: (String List) (Not Required)<br/>
Required if hasDefaultOffhand is true and isDefaultOffhandWeapon is false. List of shield types class can use. First one is the default. <br/><br/>
<b>Values:</b> BUCKLER, SHIELD;

### 8. hasDefaultOffhand: (Boolean)<br/>
Does player hold a weapon or shield in offhand by default. Default weapon type most be one handed.

### 9. isDefaultOffhandWeapon: (Boolean) (Not Required)<br/>
Required if hasDefaultOffhand is true. Is default offhand is default weapon? If false default offhand is default shield.

### 10. skill + [One, Two, Three, Passive, Ultimate]: (Configuration) (Not Required)<br/>
Skills of the class.

### 10.1. name: (String) (Required)<br/>
Name of the skill.

### 10.2. customModelData: (Integer) (Required)<br/>
Skill icons are stored in STONE_PICKAXE in GoA resource pack via CustomModelData. Which CustomModelData stores the icon for this skill?

### 10.3. description: (String) (Required)<br/>
Description of the skill.

### 10.4. manaCosts: (Integer List) (Required)<br/>
Mana cost of the skill from skill level-1 to skill level-6.


### 10.5. cooldowns: (Integer List) (Required)<br/>
Cooldown of the skill from skill level-1 to skill level-6.

### 10.6. trigger: (Skill Configuration) (Required)<br/>
SkillComponents to execute.