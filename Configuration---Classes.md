A class is the primary adventuring style of a player character which determines the type of weapons and armor it can use, as well as what skills it will gain throughout its adventures.

Here is an example class configuration file without skills since skill configuration is another topic:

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
    hasDefaultOffhand: true
    isDefaultOffhandWeapon: true
    skillOne:
    skillTwo:
    skillThree:
    skillPassive:
    skillUltimate:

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
List of weapon types class can use. First one is the default.
Values: 

1. color: (String)<br/>
In which color the class name is displayed. 

1. color: (String)<br/>
In which color the class name is displayed. 

1. color: (String)<br/>
In which color the class name is displayed. 

1. color: (String)<br/>
In which color the class name is displayed. 