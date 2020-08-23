Quests are separated by sets. You can define which sets plugin should load in quests/config.yml. Here the only quest set is `tutorialQuests`.
```yml
questLineList:
  - "tutorialQuests"
```
## Configuration Guide
```yml
questID: (Integer)
ID of the quest, must be uniquie.
npcToTakeFrom: (Integer)
ID of NPC to start the quest from, stored in the citizens config.
npcToComplete: (Integer)
ID of NPC to turn in the quest from, stored in the citizens config.
name: (String)
Name of the quest.
story: (String List)
Explanation or lore of the quest.
startMsg: (String) (not required)
The message to send to player on quest start.
turnInMsg: (String) (not required)
The message to send to player on quest turn in.
objectiveTextList: (String List)
Objectives to display to player in TABLIST.
moneyPrize: (Integer)
Money player will earn on turn in.
expPrize: (Integer)
Experience player will earn on turn in.
requiredLevel: (Integer)
Required level to accept the quest.
requiredQuests: (Integer List) (not required)
ID of required quests to be able to accept this quest.
advancementMaterial: (String)
Material to use in the advancements we show on events about this quest. (like accept, complete, turn in)
task + order: (Task Section)
Guide about Task Section => https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Configuration---Quest-Tasks
itemPrize + order: (ItemReference Section) (not required)
Guide about ItemReference Section => https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Configuration---Item-Reference
onAcceptAction + order: (Quest Action Section) (not required)
onCompleteAction + order: (Quest Action Section) (not required)
onTurnInAction + order: (Quest Action Section) (not required)
Guide about Action Section => https://github.com/Lix3nn53/GuardiansOfAdelia/wiki/Configuration-Quest-Actions
```
### Example Quest Set
```yml
quest1:
  questID: 1
  npcToTakeFrom: 0
  npcToComplete: 9
  name: "Entrance to the unknown"
  story:
    - "Adelia had been living in peace for a long time so"
    - "the need for Guardians decreased over time."
    - "You are one of a few Guardians of this era."
    - "Suddenly a strange dark castle appeared"
    - "in wild lands of Adelia."
    - "Can Adelia overcome this threat after such a long time?"
  startMsg: "&eHold &l&6TAB KEY &r&eto see your quest list!"
  objectiveTextList:
    - "Talk to Arnas!"
  turnInMsg: "Accept your new quest from Arnas"
  moneyPrize: 0
  expPrize: 0
  requiredLevel: 90
  advancementMaterial: "RED_NETHER_BRICKS"
quest2:
  questID: 2
  npcToTakeFrom: 9
  npcToComplete: 10
  name: "To the rescue"
  story:
    - "We need more guardians to deal"
    - "with darkness' foes!"
  startMsg: "Learn your skills to get ready! Open menu by clicking Menu-Book from your inventory(E key), then learn your skills from character menu to get ready to fight!"
  objectiveTextList:
    - "Open menu by clicking Menu-Book from your inventory(E key), then.."
    - "..learn your skills from character menu to get ready to fight!"
    - "TASK_PROGRESS_1 then talk to Elysea"
  turnInMsg: "Accept your new quest from Elysea"
  moneyPrize: 0
  expPrize: 0
  requiredLevel: 90
  requiredQuests:
    - 1
  advancementMaterial: "RED_NETHER_BRICKS"
  task1:
    taskType: "TaskKill"
    mobKey: "TUTORIAL_1"
    amountNeeded: 5
```
