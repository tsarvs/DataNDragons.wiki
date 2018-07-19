## Character Creator
This table, dbo.CHARACTERS, is one of the most central-most tables in the design, as it allows you to keep track of your characters in your campaign. It should hold/point to all the data necessary to create a character. 

Tables connected to CHARACTER
* SKILL
* ABILITY
* CLASS ([see Class Creator](https://github.com/tsarvs/DataNDragons/wiki/Features#class-creator))
* RACE ([see Race Creator](https://github.com/tsarvs/DataNDragons/wiki/Features#race-creator))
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

Each race also has an ability score and a skill score that holds all of the racial modifiers. The BACKGROUND table is also  connected to RACE via the RACE_BACKGROUND table.

Editor's note: Now that I think of it, I should probably connect the proficiencies table to race as well, and maybe I should also refactor the RACE_BACKGROUND table so there is only one background max per race. On top of that I should also add a racial speed attribute.

## Item Creator
There are a few tables that tie into ITEM. First, you are able to specify the weight and gp of the item. Furthermore, each character has access to one inventory, which keeps track of not only which items should be in which item's inventory but also the quantity of the item in said persons inventory. 

This also means that if two characters both have the same type of item, that it wont have to be recorded twice in the ITEMS table. For example, say character A has 20 golden arrows, and player b has only 15 golden arrows. You would only have to specify "Golden Arrow" in the ITEM table once, and then have both character's inventories point to that, with person a having 20 and person b having 15.

Each item can also have a background to it if a DM wanted to give a particular trinket a story to go off of.

Editor's Note: Wow, I forgot to add a name attribute to the ITEM table, so that something I should probably add. I also would like to extend this functionality to allow for DMs to create sentient magic items, meaning that they may have some basic abilities and skills. For now, I would suggest a DM creates a sentient magic item by logging it within the CHARACTERS table.

## Spellbook
The SPELLBOOK table is the mapping between a row in SPELLS and a row in CHARACTER, meaning that each character has one spellbook with the ability to hold multiple spells in it. Each spell will have to be user-defined, but it can be stored in the SPELLS database. On top of that, the CHARACTERS table is connected to the SPELL_SLOTS database twice (one for holding max spell slots, another for holding remaining spell slots) that allows users to keep track of their characters spell slots. 

## Inventory

## Location Mapper
