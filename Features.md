## Character Creator
This table, dbo.CHARACTERS, is one of the most central-most tables in the design, as it allows you to keep track of your characters in your campaign. It should hold/point to all the data necessary to create a character. 

Tables connected to CHARACTER
* SKILL
* ABILITY
* CLASS
* RACE
* BACKGROUND
* FEATS
* SPELLS ([see Spellbook](https://github.com/tsarvs/DataNDragons/wiki/Features#spellbook))
* ITEM ([see Inventory](https://github.com/tsarvs/DataNDragons/wiki/Features#inventory))
* PROFICIENCY
* CAMPAIGN_PLAYER_CHARACTER

## Campaign Timeline
These tables are used to record events that have occurred in the game. There is a special EVENT_TYPES table that will allow users to specify exactly what kind of events they want to record in the database (ie combat, met new character, player character died, etc). Furthermore, the EVENT_OCCURRED table holds the actual event that is being recorded. Because events that occurred can have multiple types (ie you could have had a player character die in combat), there is also the EVENT_OCCURRED_TYPES table that will allow the user to map none, one, or many event types to an event occurrence.

Also each campaign will be setup with one timeline. There is a foreign key in EVENT_OCCURRED that points back to its corresponding campaign.

## Questline Planner
These set of tables allow the user to create overarching quest lines, and populate said quest lines with individual quests. The QUESTLINE table is connected to QUESTLINE_BACKGROUND, that holds text about the general purpose and reason why the player characters will have that quest line.

QUEST also has a corresponding QUESTS_BACKGROUND table that holds similar data, but on a more granular scale.

## Class Creator
Each class is defined in the table CLASS. There, the table holds data on the ability and skill modifiers. The class logic within the database also allows for multiclassing. That means that each row in the table CHARACTER is able to have none, one, or multiple classes. The maapping between CHARACTER and CLASS can be found in the table CHARACTER_CLASSES.

Editor's note: In the future I intend to add class proficiencies and feats to the logic as well. 

## Race Creator
Similar to the structure of classes, the structure of the schema allows for users to define their own races in their campaign. Unlike a Character's class, however, one cannot have multiple races. With that being said the mapping between CHARACTER and RACE can be found directly in the CHARACTER table.

Each race also has an ability score and a skill score that holds all of the racial modifiers.

Editor's note: Now that I think of it, I should probably connect the proficiencies table to race as well. On top of that I should also add racial speed.

## Item Creator

## Spellbook

## Inventory

## Location Mapper
