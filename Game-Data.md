## Table of Contents
1. [Getting the game data](#getting-the-game-data)
2. [Main data objects](#main-data-objects)

## Getting the game data
To retrieve game data from the api you will need to use the `/data` endpoint. If you do not have the latest game data version id you will need to first send a request to `/metadata` and grab the value from  _"latestGamedataVersion"_ and use it for the _"version"_ parameter. The request body will look like this:
```json
{
 "payload": {
    "version": "0.28.6:benKkOetTsaMZVWKY4E-LA",
    "includePveUnits": true,
    "requestSegment": 0 //or "items": "-1" 
 },
 "enums": false
}
```
**`includePveUnits`**\
Specifies whether you want the game data to include NPC unit information. Currently this option only affects the NPC information found within the units object and will reduce the file size of it by 30+ MB.

**`requestSegment`**\
Used to indicate if you want all of the data at once or to request it in pieces. When requesting it in pieces each segment will still return all available objects, but only specific ones will have the data in them. You can find a list of the specific objects that get returned with data in them below for each value. Size estimates are from 2023.
>`0` = All data, 200+ MB\
>`1` = Partial data, about 50 MB\
>`2` = Partial data, about 50 MB\
>`3` = Partial data, 80+ MB, 50+ MB with includePveUnits: false\
>`4` = Partial data, 25+ MB

<details>
<summary><b><code>requestSegment: 1</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li><a href="#battleenvironments">battleEnvironments</a></li>
<li><a href="#battleTargetingRule">battleTargetingRule</a></li>
<li><a href="#category">category</a></li>
<li><a href="#effect">effect</a></li>
<li><a href="#effectIconPriority">effectIconPriority</a></li>
<li><a href="#environmentCollection">environmentCollection</a></li>
<li><a href="#equipment">equipment</a></li>
<li><a href="#eventSampling">eventSampling</a></li>
<li><a href="#guildBanner">guildBanner</a></li>
<li><a href="#helpEntry">helpEntry</a></li>
<li><a href="#material">material</a></li>
<li><a href="#persistentVfx">persistentVfx</a></li>
<li><a href="#playerPortrait">playerPortrait</a></li>
<li><a href="#playerTitle">playerTitle</a></li>
<li><a href="#powerUpBundle">powerUpBundle</a></li>
<li><a href="#requirement">requirement</a></li>
<li><a href="#skill">skill</a></li>
<li><a href="#socialStatus">socialStatus</a></li>
<li><a href="#table">table</a></li>
<li><a href="#targetingSet">targetingSet</a></li>
<li><a href="#timeZoneChangeConfig">timeZoneChangeConfig</a></li>
<li><a href="#unlockAnnouncementDefinition">unlockAnnouncementDefinition</a></li>
<li><a href="#xpTable">xpTable</a></li>
</ul>
</details>

<details>
<summary><b><code>requestSegment: 2</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li><a href="#ability">ability</a></li>
<li><a href="#challenge">challenge</a></li>
<li><a href="#challengeStyle">challengeStyle</a></li>
<li><a href="#cooldown">cooldown</a></li>
<li><a href="#dailyActionCap">dailyActionCap</a></li>
<li><a href="#energyReward">energyReward</a></li>
<li><a href="#galacticBundle">galacticBundle</a></li>
<li><a href="#guildExchangeItem">guildExchangeItem</a></li>
<li><a href="#guildRaid">guildRaid</a></li>
<li><a href="#linkedStoreItem">linkedStoreItem</a></li>
<li><a href="#modRecommendation">modRecommendation</a></li>
<li><a href="#mysteryBox">mysteryBox</a></li>
<li><a href="#mysteryStatMod">mysteryStatMod</a></li>
<li><a href="#raidConfig">raidConfig</a></li>
<li><a href="#recipe">recipe</a></li>
<li><a href="#savedSquadConfig">savedSquadConfig</a></li>
<li><a href="#scavengerConversionSet">scavengerConversionSet</a></li>
<li><a href="#seasonDefinition">seasonDefinition</a></li>
<li><a href="#seasonDivisionDefinition">seasonDivisionDefinition</a></li>
<li><a href="#seasonRewardTable">seasonRewardTable</a></li>
<li><a href="#seasonLeagueDefinition">seasonLeagueDefinition</a></li>
<li><a href="#starterGuild">starterGuild</a></li>
<li><a href="#statMod">statMod</a></li>
<li><a href="#statModSet">statModSet</a></li>
<li><a href="#statProgression">statProgression</a></li>
<li><a href="#territoryBattleDefinition">territoryBattleDefinition</a></li>
<li><a href="#territoryTournamentDefinition">territoryTournamentDefinition</a></li>
<li><a href="#territoryTournamentDivisionDefinition">territoryTournamentDivisionDefinition</a></li>
<li><a href="#territoryTournamentLeagueDefinition">territoryTournamentLeagueDefinition</a></li>
<li><a href="#territoryWarDefinition">territoryWarDefinition</a></li>
<li><a href="#unitGuideDefintion">unitGuideDefintion</a></li>
<li><a href="#warDefinition">warDefinition</a></li>
</ul>
</details>

<details>
<summary><b><code>requestSegment: 3</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li><a href="#relicTierDefinition">relicTierDefinition</a></li>
<li><a href="#units">units</a></li>
</ul>
</details>

<details>
<summary><b><code>requestSegment: 4</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li><a href="#artifactDefinition">artifactDefinition</a></li>
<li><a href="#artifactTierDefinition">artifactTierDefinition</a></li>
<li><a href="#calendarCategoryDefinition">calendarCategoryDefinition</a></li>
<li><a href="#campaign">campaign</a></li>
<li><a href="#conquestDefinition">conquestDefinition</a></li>
<li><a href="#conquestMission">conquestMission</a></li>
<li><a href="#consumableDefinition">consumableDefinition</a></li>
<li><a href="#consumableType">consumableType</a></li>
<li><a href="#consumableTierDefinition">consumableTierDefinition</a></li>
<li><a href="#dailyLoginRewardDefinition">dailyLoginRewardDefinition</a></li>
<li><a href="#datacronSet">datacronSet</a></li>
<li><a href="#datacronTemplate">datacronTemplate</a></li>
<li><a href="#datacronAffixTemplateSet">datacronAffixTemplateSet</a></li>
<li><a href="#datacronHelpEntry">datacronHelpEntry</a></li>
<li><a href="#recommendedSquad">recommendedSquad</a></li>
<li><a href="#territoryTournamentDailyRewardTable">territoryTournamentDailyRewardTable</a></li>
<li><a href="#unitGuideLayout">unitGuideLayout</a></li>
</ul>
</details>

**`items`**\
This parameter can be used in place of requestSegment to indicate the exact collection(s) to include in the response. It is a binary mask corresponding to each collection in the response, and whether it should be populated or not. Like requestSegment all collection names will be returned, but only the indicated ones will have data in them. Below is a list of all available collections and the value associated to them. The sum of all requested collections is used as the value to include in the payload.

<details>
<summary>Available collections (<a href="#items-list">Click here for copyable object</a>):</summary>
<ul>
<li>Everything | -1</li>
<li><a href="#category">category</a> | 1</li>
<li><a href="#unlockAnnouncementDefinition">unlockAnnouncementDefinition</a> | 2</li>
<li><a href="#skill">skill</a> | 4</li>
<li><a href="#equipment">equipment</a> | 8</li>
<li><a href="#effect">effect</a> | 16</li>
<li>tables | 32
<ul>
 <li><a href="#xpTable">xpTable</a></li>
 <li><a href="#table">table</a></li>
</ul>
</li>
<li><a href="#battleEnvironments">battleEnvironments</a> | 64</li>
<li><a href="#eventSampling">eventSampling</a> | 128</li>
<li><a href="#targetingSet">targetingSet</a> | 256</li>
<li><a href="#requirement">requirement</a> | 512</li>
<li><a href="#powerUpBundle">powerUpBundle</a> | 1024</li>
<li><a href="#guildBanner">guildBanner</a> | 2048</li>
<li><a href="#battleTargetingRule">battleTargetingRule</a> | 4096</li>
<li><a href="#persistentVfx">persistentVfx</a> | 8192</li>
<li><a href="#material">material</a> | 16384</li>
<li><a href="#playerTitle">playerTitle</a> | 32768</li>
<li><a href="#playerPortrait">playerPortrait</a> | 65536</li>
<li><a href="#timeZoneChangeConfig">timeZoneChangeConfig</a> | 131072</li>
<li><a href="#environmentCollection">environmentCollection</a> | 262144</li>
<li><a href="#effectIconPriority">effectIconPriority</a> | 524288</li>
<li><a href="#socialStatus">socialStatus</a> | 1048576</li>
<li><a href="#ability">ability</a> | 2097152</li>
<li><a href="#statProgression">statProgression</a> | 4194304</li>
<li>challengeDefintions | 8388608
<ul>
 <li><a href="#challenge">challenge</a></li>
 <li><a href="#challengeStyle">challengeStyle</a></li>
</ul>
</li>
<li><a href="#warDefinition">warDefinition</a> | 16777216</li>
<li>statModDefintions | 33554432
<ul>
 <li><a href="#statModSet">statModSet</a></li>
 <li><a href="#statMod">statMod</a></li>
</ul>
</li>
<li><a href="#recipe">recipe</a> | 67108864</li>
<li><a href="#modRecommendation">modRecommendation</a> | 134217728</li>
<li><a href="#scavengerConversionSet">scavengerConversionSet</a> | 268435456</li>
<li>guildDefinitions | 536870912
<ul>
 <li><a href="#raidConfig">raidConfig</a></li>
 <li><a href="#guildRaid">guildRaid</a></li>
 <li><a href="#guildExchangeItem">guildExchangeItem</a></li>
 <li><a href="#territoryBattleDefinition">territoryBattleDefinition</a></li>
 <li><a href="#territoryWarDefinition">territoryWarDefinition</a></li>
 <li><a href="#starterGuild">starterGuild</a></li>
 <li><a href="#territoryTournamentDefinition">territoryTournamentDefinition</a></li>
 <li><a href="#seasonDefinition">seasonDefinition</a></li>
 <li><a href="#seasonLeagueDefinition">seasonLeagueDefinition</a></li>
 <li><a href="#seasonDivisionDefinition">seasonDivisionDefinition</a></li>
 <li><a href="#seasonRewardTable">seasonRewardTable</a></li>
 <li><a href="#territoryTournamentLeagueDefinition">territoryTournamentLeagueDefinition</a></li>
 <li><a href="#territoryTournamentDivisionDefinition">territoryTournamentDivisionDefinition</a></li>
 <li><a href="#savedSquadConfig">savedSquadConfig</a></li>
 <li><a href="#guildRaidGlobalConfig">guildRaidGlobalConfig</a></li>
</ul>
</li>
<li>mysteryDefinitions | 1073741824
<ul>
 <li><a href="#mysteryBox">mysteryBox</a></li>
 <li><a href="#mysteryStatMod">mysteryStatMod</a></li>
</ul>
</li>
<li><a href="#cooldown">cooldown</a> | 2147483648</li>
<li><a href="#dailyActionCap">dailyActionCap</a> | 4294967296</li>
<li><a href="#energyReward">energyReward</a> | 8589934592</li>
<li><a href="#unitGuideDefinition">unitGuideDefinition</a> | 17179869184</li>
<li>galacticBundleDefinitions | 34359738368
<ul>
 <li><a href="#galacticBundle">galacticBundle</a></li>
 <li><a href="#linkedStoreItem">linkedStoreItem</a></li>
</ul>
</li>
<li><a href="#relicTierDefinition">relicTierDefinition</a> | 68719476736</li>
<li><a href="#units">units</a> | 137438953472</li>
<li><a href="#campaign">campaign</a> | 274877906944</li>
<li>conquest | 549755813888
<ul>
 <li><a href="#conquestDefinition">conquestDefinition</a></li>
 <li><a href="#conquestMission">conquestMission</a></li>
 <li><a href="#artifactDefinition">artifactDefinition</a></li>
 <li><a href="#consumableDefinition">consumableDefinition</a></li>
 <li><a href="#consumableType">consumableType</a></li>
 <li><a href="#artifactTierDefinition">artifactTierDefinition</a></li>
 <li><a href="#consumableTierDefinition">consumableTierDefinition</a></li>
</ul>
</li>
<li><a href="#recommendedSquad">recommendedSquad</a> | 2199023255552</li>
<li><a href="#abilityDecisionTrees">abilityDecisionTrees</a> | 1099511627776</li>
<li><a href="#unitGuideLayout">unitGuideLayout</a> | 4398046511104</li>
<li><a href="#dailyLoginRewardDefinition">dailyLoginRewardDefinition</a> | 8796093022208</li>
<li><a href="#calendarCategoryDefinition">calendarCategoryDefinition</a> | 17592186044416</li>
<li><a href="#territoryTournamentDailyRewardTable">territoryTournamentDailyRewardTable</a> | 35184372088832</li>
<li>datacrons | 70368744177664
<ul>
 <li><a href="#datacronSet">datacronSet</a></li>
 <li><a href="#datacronTemplate">datacronTemplate</a></li>
 <li><a href="#datacronAffixTemplateSet">datacronAffixTemplateSet</a></li>
 <li><a href="#datacronHelpEntry">datacronHelpEntry</a></li>
</ul>
</li>
<li><a href="#displayableEnemy">displayableEnemy</a> | 140737488355328</li>
<li><a href="#episodeDefinition">episodeDefinition</a> | 281474976710656</li>
<li><a href="#lightspeedToken">lightspeedToken</a> | 1125899906842624</li>
<li><a href="#eraDefinition">eraDefinition</a> | 2251799813685248</li>

</ul>
</details>

<br />

## Main data objects
The game's data is separated into several main collections. Most of the collections point to the other main collections to get additional information. This section will go over a brief description of what each collection contains and what it is used for. It will also include the main key used to identify the objects within that specific collection and the id used by the other main collections to reference them.

_IMPORTANT:_ All values in the _**nameKey**_ and _**descKey**_ keys require using the data from the /localization endpoint to convert the value to the in-game displayed value.

**LEGEND:**
>**Identifier:** is the key that contains the value used to point at that specific element/object within the main collection.\
>**Reference ID:** the key in another collection that points to the Identifier in the collection being talked about.\
>**Referenced in:** the name of the main collection the reference ID can be found in along with the key that holds the location of the reference id. The symbol => is used to indicate within.
<details>
<summary><b>Example:</b></summary>
<pre>
//Main Object
units: [
   0: {
      "id": "BB8:SEVEN_STAR",    //Identifier A
      "baseId": "BB8",           //Identifier B
      ...
   },...
]
//Referenced in object for ID A
//Reference ID = id
//Referenced in = requirement => requirementItem
requirement: [
   0: {
      "requirementItem": [
         0: {
            "id": "BB8:SEVEN_STAR",
            ...
         },...
      ],...
   },...
]
//Referenced in object for ID B
//Reference ID = unitBaseId
//Reference in = unitGuideDefinition
unitGuideDefinition: [
   0: {
      unitBaseId: "BB8",
      ...
   },...
]
</pre>
</details>

### ability
Contains mechanics and descriptions for each ability in the game.\
Used for displaying in-game descriptions and ability mechanics.
>**Identifier:** _id_\
>**Reference ID:** _abilityId_\
>**Referenced in:**\
>&nbsp;&nbsp;`units` => _basicAttackRef_\
>&nbsp;&nbsp;`units` => _limitBreakRef_\
>&nbsp;&nbsp;`units` => _uniqueAbilityRef_\
>&nbsp;&nbsp;`units` => _leaderAbilityRef_\
>&nbsp;&nbsp;`artifactDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`consumeableDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`conquestMission` => _grantedAbility_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _strategicAbilities_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _grantedAbilities_\
>&nbsp;&nbsp;`datacronAffixTemplateSet` => _affix_\
>**Reference ID:** _abilityReference_\
>**Referenced in:** `skill`

### artifactDefinition
Contains the information and mechanics for all Data Disks.\
Used for showing Data Disk information and granted mechanics.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### artifactTierDefinition
Contains the rarity information for Data Disks.\
Used for getting rarity level and icon asset for Data Disks.
>**Identifier:** _id_\
>**Reference ID:** _tierId_\
>**Referenced in:** `artificatDefinition`

### battleEnvironments
Contains lists of environment prefabs and the sound file names that goes with them.\
Used for finding assets for `campaign`.
>**Identifier:** _prefab_\
>**Reference ID:** _prefab_\
>**Referenced in:** `campaign` => _environment_

### battleTargetingRule
Contains targeting rules and definitions for abilities.\
Used for ability mechanics.
>**Identifier:** _id_\
>**Reference ID:** _targetRuleId_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _grantedAbilities_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _grantedAbilities_\
>&nbsp;&nbsp;`artifactDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`consumeableDefinition` => _grantedAbility_\
>**Reference ID:** _targetRule_\
>**Referenced in:** `datacronAffixTemplateSet` => _affix_\
>**Reference ID:** _allyTargetingRule_\
>**Referenced in:** `ability`\
>**Reference ID:** _preferredEnemyTargetingRuleIdList_, _preferredAllyTargetingRuleIdList_\
>**Referenced in:** `ability` => _aiParams_

### calendarCategoryDefinition
Contains details for Calendar categories.\
Used for calendar functionality and sort order.
>**Identifier:** _id_\
>**Reference ID:** _category_\
>**Referenced in:** `dailyLoginRewardDefinition`

### campaign
Contains the information for all the playable content in the game that involves battles, such as Territory Battles, Cantina Battles, Marquees, and events. _This object uses many identifiers including ones for mission nodes, events, territory zones, etc.. The identifier listed below is only referencing the main campaign object that holds each type of content, Cantina Battles, Light Side Battles, Territory Battles, etc._\
Used for defining many aspects about the content in the game including enemies, rewards, and battle modifiers.
>**Identifier:** _id_\
>**Reference ID:** _campaignId_\
>**Referenced in:**\
>&nbsp;&nbsp;`equipment` => _missionIdentifier_\
>&nbsp;&nbsp;`material` => _missionIdentifier_\
>&nbsp;&nbsp;`statMod` => _missionIdentifier_\
>&nbsp;&nbsp;`unitGuideDefinition` => _campaignElementIdentifier_\
>**Reference ID:** _feature_\
>**Referenced in:** `unlockAnnouncementDefinition`\
>**Reference ID:** _id_\
>**Referenced in:** `territoryBattleDefinition`\
>**Other references:**\
>&nbsp;&nbsp;Also included in string for _"actionLinkDef.link"_ within `challenege`\
>&nbsp;&nbsp;Also included in _"id"_ for _"requirementItem"_ within `requirement`

### category
Contains lists of categories including alignment, professions, and factions.\
Used for converting the category id to the actual names used in-game and to show if the category is visible in-game.
>**Identifier:** _id_\
>**Reference ID:** _categoryId_\
>**Referenced in:**\
>&nbsp;&nbsp;`units`\
>&nbsp;&nbsp;`effect` => _category_\
>&nbsp;&nbsp;`ability` => _category_\
>&nbsp;&nbsp;`battleTargetingRule` => _category_\
>&nbsp;&nbsp;`campaign` => _entryCategoryAllowed_\
>&nbsp;&nbsp;`conquestMission` => _entryCategoryAllowed_

### challenge
Contains the information related to all quests, achievements, feats, and dailies.\
Used for defining rewards, completion requirements, and in-game details for the above.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none\
>**Notes:** Even though every game mode that has a feat is defined in the game data, none of them include references to those feats in challenges. Feats use their id to point to what game mode and run of it they are used for.

### challengeStyle
Contains further details on challenges.\
Used to get assets, quest giver name (if any), and quest titles
>**Identifier:** _id_\
>**Reference ID:** _styleId_\
>**Referenced in:** `challenge`

### conquestDefinition
Contains the details for every run of Conquest.\
Used for getting conquest rewards, requirements, and sector information.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### conquestMission
Contains additional details for each node in Conquest.\
Used for getting assets, entry requirements, node energy cost, and node specific rewards.
>**Identifier:** _id_\
>**Reference ID:** _conquestArcadeMissionId_\
>**Referenced in:** `conquestDefinition` => _node_

### consumableDefinition
Contains details for each consumable used in Conquest such as stims and boosters.\
Used for defining granted mechanics, functionality and information for consumables.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `mysteryBox` => _previewItem_

### consumableTierDefinition
Contains additional details for Conquest consumables.\
Used for getting rarity and assets for consumables.
>**Identifier:** _id_\
>**Reference ID:** _tierId_\
>**Referenced in:** `consumableDefinition`

### consumableType
Contains additional details for Conquest consumables.\
Used for getting type and assets for consumables.
>**Identifier:** _typeId_\
>**Reference ID:** _consumableTypeId_\
>**Referenced in:** `consumableDefinition`

### cooldown
Contains a list of objects related to refresh cooldown costs and details for different things in the game.\
Used for getting cooldown refresh cost amounts.
>**Identifier:** _typeId_\
>**Reference ID:** none\
>**Referenced in:** none

### dailyActionCap
Contains a list of objects relating to refresh\purchase limits and amounts for missions, stores, data cards and various other things in the game.\
Used for getting limits and amounts for refreshing above.
>**Identifier:** _id_\
>**Reference ID:** _dailyBattleCapKey_\
>**Referenced in:** `campaign` => _campaignNodeMission_

### dailyLoginRewardDefinition
Contains all of the login calendars.\
Used for showing rewards and details for calendars.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `requirement`

### datacronSet
Contains a list of all datacron sets.\
Used to define the expiration date for the datacron and holds ids for retrieving reroll amounts, upgrade costs, and dismantle details. Also includes assets.
>**Identifier:** _id_\
>**Reference ID:** _setId_\
>**Referenced in:** `datacronTemplate`

### datacronTemplate
Contains a list of templates for each datacron set along with variations that have set bonuses at datacron levels 3, 6, and/or 9.\
Used to define the requirements to activate each bonus and holds the id for the bonus mechanic details.
>**Identifier:** _id_\
>**Reference ID:** _referenceTemplateId_\
>**Referenced in:** `datacronTemplate`\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`territoryWarDefinition` => _detailedReward_\
>&nbsp;&nbsp;`mysteryBox` => _previewItem_\
>&nbsp;&nbsp;`conquestDefinition` => _primaryReward_, _detailedReward\
>&nbsp;&nbsp;`dailyLoginRewardDefinition` => _reward_

### datacronAffixTemplateSet
Contains a list of bonus mechanic details.\
Used to retrieve bonus details such as stat amounts and the ids for the details of any bonus ability mechanic.
>**Identifier:** _id_\
>**Reference ID:** _affixTemplateSetId_\
>**Referenced in:** `datacronTemplate` => _tier_\
>**Reference ID:** _initialAffixTemplateSetId_\
>**Referenced in:** `datacronTemplate` => _tier_

### datacronHelpEntry
Contains a list of the help entries found within the game for datacrons.\
Used for giving help details.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### effect
Contains a detailed list of all effects for abilities.\
Used for defining mechanics and functionality for abilities including status effects.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `ability` => _effectReference_\
>**Reference ID:** _abilityId_\
>**Referenced in:** `datacronAffixTemplateSet` => _affix_

### effectIconPriority
Contains an array of all effect icons.\
Used for determining in-game order of icons.
>**Identifier:** none\
>**Reference ID:** _persistentIcon_\
>**Referenced in:** `effect`

### energyReward
Contains information about the free daily bonus energy.\
Used for bonus energy definitions and functionality.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### environmentCollection
Contains a list of environment prefabs.\
Used for getting environment assets.
>**Identifier:** _id_\
>**Reference ID:** _environmentCollectionId_\
>**Referenced in:** `campaign` => _campaignNodeEncounter_

### episodeDefinition
Contains breakdown of the current Era into the three Episodes.\
Used for getting specific Episode units are unlocked during along with rewards and quest information.\
>**Identifier:** _id_\
>**Reference ID:** _array element number 0-2_\
>**Referenced in:** `eraDefinition` => _episode_

### equipment
Contains all of the gear in the game.\
Used for defining details, stats, and locations of gear.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** `units` => _equipmentSet_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`challenge` => _reward_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_\
>&nbsp;&nbsp;`guildExchangeItem` => _item_\
>&nbsp;&nbsp;`mysteryBox` => _previewItem_\
>&nbsp;&nbsp;`recipe` => _ingredients_\
>&nbsp;&nbsp;`scavengerConversionSet` => _consumable_\
>**Reference ID:** _equipmentId_\
>**Referenced in:** [/player endpoint](Player-Data)

### eraDefinition
Contains majority of data about the Era including the Coliseum.\
Used for getting the current Era data including detailed information about the Coliseum.\
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### eventSampling
Contains a small list of data.\
Is not used in relation to any of the other available data.
>**Identifier:** _eventId_\
>**Reference ID:** none\
>**Referenced in:** none

### galacticBundle
Contains the information for the Hyperdrive Bundle.\
Used for showing in-game details and rewards for the bundle.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### guildBanner
Contains the details for the Guild Logo.\
Used for defining the logo and color for Guild logos.
>**Identifier:** within _logoDefinition_ => _id_\
>**Reference ID:** _guildBannerLogoID_\
>**Referenced in:** `socialStatus` => _guildLogo_

### guildExchangeItem
Contains a list of all the resources that can be requested in Guild Exchange.\
Used for defining what resources, such as gear, that can be requested.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### guildRaid
Contains a list of guild raids.\
Used for basic information and assets for in-game raids screen.
>**Identifier:** _id_\
>**Reference ID:** _campaignNodeId_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _campaignNode_\
>&nbsp;&nbsp;`equipment` => _missionIdentifier_\
>&nbsp;&nbsp;`material` => _missionIdentifier_

### helpEntry
Contains information for in-game Help menu.\
Used for getting information found on help screen.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### lightspeedToken
Contains Lightspeed Token data.\
Used for getting Lightspeed Token data.\
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `challenge` => _reward_

### linkedStoreItem
Contains a list of store items linked to journey guide events.\
Used for displaying Data Cards and bundles related to acquiring units for Journey Guide events.
>**Identifier:** _linkId_\
>**Reference ID:** _activityId_\
>**Referenced in:** `unitGuideDefinition`

### material
Contains information on all materials and resources in the game except gear.\
Used for getting details and locations for game resources including relics, shards, and slicing materials.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`dailyLoginRewardDefinition` => _reward_\
>&nbsp;&nbsp;`recipe` => _ingredients_\
>&nbsp;&nbsp;`scavengerConversionSet` => _item_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_

### modRecommendation
Contains a list of mod recommendations for each character in the game.\
Used for showing recommeded mods.
>**Identifier:** _id_\
>**Reference ID:** _recommendationSetId_\
>**Referenced in:** `units` => _modRecommendation_

### mysteryBox
Contains details on all prize boxes in the game.\
Used for getting the information and contents of prize boxes rewarded in various game modes.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _primaryReward_\
>&nbsp;&nbsp;`campaign` => _detailedReward_\
>&nbsp;&nbsp;`conquestDefinition` => _primaryReward_\
>&nbsp;&nbsp;`conquestDefinition` => _detailedReward_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _primaryReward_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _detailedReward_\
>&nbsp;&nbsp;`territoryWarDefinition` => _primaryReward_\
>&nbsp;&nbsp;`territoryWarDefinition` => _detailedReward_\
>&nbsp;&nbsp;`challenge` => _reward_

### mysteryStatMod
Contains a list of mod reward definitions.\
Used for getting the details of the mods such as tier, rarity and set.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`campaign` => _firstCompleteRewardPreview_\
>&nbsp;&nbsp;`campaign` => _instanceFirstCompleteRewardPreview_\
>&nbsp;&nbsp;`mysteryBox` => _previewItem_

### persistentVfx
Contains a list of visual effects.\
Used for getting assets.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `effect` => _persistentVfxReference_

### playerPortrait
Contains a list of all player portraits.\
Used for getting player portraits details.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`challenge` => _reward_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_\
>**Reference ID:** _playerPortraitId_\
>**Referenced in:** `socialStatus` => _chatPortraits_

### playerTitle
Contains a list of all player titles.\
Used for getting player title details.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `challenge` => _reward_\
>**Reference ID:** _playerTitleId_\
>**Referenced in:** `socialStatus` => _chatTitles_

### powerUpBundle
Contains a list of gear/power up bundles to offer at set player levels.\
Used for advertising power up bundles.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### raidConfig
Contains a small list of raid settings.\
Used for defining roster refreshes.
>**Identifier:** _id_\
>**Reference ID:** _raidConfigId\
>**Referenced in:** `campaign` => _compaignNodeMission_

### recipe
Contains a list of all recipes.\
Used for defining the ingredients and result of gear, character unlocking/upgrading, skill upgrading, relics, and mod slicing.
>**Identifier:** _id_\
>**Reference ID:** _recipeId_\
>**Referenced in:**\
>&nbsp;&nbsp;`skill` => _tier_\
>&nbsp;&nbsp;`equipment`\
>**Reference ID:** _creationRecipeReference_\
>**Referenced in:** `units`\
>**Reference ID:** _upgradeCostRecipeId_, _dustGrantRecipeId_, _rerollCostRecipeId_\
>**Referenced in:** `datacronSet` => _tier_\
>**Reference ID:** _promotionRecipeReference_\
>**Referenced in:** `units`\
>**Reference ID:** _value_\
>**Referenced in:** `table` => _row_

### recommendedSquad
Contains a list of squads recommended for Journey Guide.\
Used for defining recommended teams in Journey Guide.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `requirement`\
>**Note:** `requirement` makes a reference to the id in elements _hideRequirement_ and _showRequirement_. You can use them to find the top level id by removing the `_Hide_Requirement` and `_Show_Requirement` from the `requirement` _id_.

### relicTierDefinition
Contains a list of relic archetypes at each relic tier.\
Used for calculating stats at each relic level.
>**Identifier:** _id_\
>**Reference ID:** _relicDefinitionId_ (array)\
>**Referenced in:** `units` => _relicDefinition_

### requirement
Contains a list of requirements for various things in the game.\
Used for defining requirements for things in the game such as territory unlocks in Territory War, ship crew requirements, shipment unlocks, and content unlocks at player levels.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`dailyLoginRewardDefinition`\
>&nbsp;&nbsp;`recipe` => _craftRequirement_\
>&nbsp;&nbsp;`recommededSquad` => _hideRequirement_\
>&nbsp;&nbsp;`recommededSquad` => _showRequirement_\
>&nbsp;&nbsp;`territoryWarDefinition` => _unlockRequirement_\
>**Reference ID:** _requirementId_\
>**Referenced in:**\
>&nbsp;&nbsp;`material` => _lookupMission_\
>&nbsp;&nbsp;`campaign` => _conditionEntryCostOverride_\
>&nbsp;&nbsp;`campaign` => _conditionalRewardsPreview_\
>**Reference ID:** _additionalActivationRequirementId_\
>**Referenced in:** `unitGuideDefinition`

### savedSquadConfig
Contains a small list of saved squad configs.\
Used for getting saved squad config for Grand Arena preset defense.
>**Identifier:** _id_\
>**Reference ID:** _savedSquadConfigId_\
>**Referenced in:** `territoryTournamentDefinition`

### scavengerConversionSet
Contains a list of relic material that is craftable by the scavenger.\
Used for getting details on gear used to create relic material along with point values.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### seasonDefinition
Contains a list of the Grand Arena season details. This also contains information on the older version of Grand Arena. The new version uses the string `_ga2_` in the id.\
Used for defining general information for Grand Arena including minimum banners needed for reward, reward table, and division skill boundaries for that season.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `territoryTournamentDefinition`


### seasonDivisionDefinition
**OUTDATED:** Contains the information for Divisions based on the old version of Grand Arena Championships that went by Galactic Power.
Used for nothing, the game uses territoryTournamentDivisionDefinition.
>
>

### seasonLeagueDefinition
**OUTDATED:** Contains the information for Leagues for the old version of Grand Arena Championships.
Used for nothing, the game uses territoryTournamentLeagueDefinition.
>
>

### seasonRewardTable
Contains rewards information for Grand Arena . This also contains information on the older version of Grand Arena. The new version uses the string `_ga2_` in the id.\
Used for defining general information for Grand Arena including minimum banners needed for reward, reward table, and division skill boundaries for that season.
>**Identifier:** _id_\
>**Reference ID:** _seasonRewardTableId_\
>**Referenced in:** `seasonDefinition`\
>**Reference ID:** _roundSeasonRewardTableId_\
>**Referenced in:** `territoryTournamentDefinition`

### skill
Contains information on abilities.\
Used for leveling information for each tier information including recipe, required levels, is zeta, is omicron, and omicron area.
>**Identifier:** _id_\
>**Reference ID:** _skillId_\
>**Referenced in:** `units` => _skillReference_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _forcedPlayerSquad_ => _skill_\
>&nbsp;&nbsp;[/player endpoint => skill](Player-Data)

### socialStatus
Contains information for in-game chat.\
Used for getting assets and information for portraits, titles, and guild logos to display in social areas such as in-game chat.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### starterGuild
Contains the information for the starter guilds.\
Used for defining starter guild information.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### statMod
Contains information on mods.\
Used for getting information on mods such as locations and tier up recipes. _Note: This object lists all mods by set, rarity, and slot. It does not have tier information like mods do in rewards which is why the id is 3 long instead of 5.
>**Identifier:** _id_\
>**Reference ID:** _definitionId_\
>**Referenced in:** [/player endpoint](Player-Data) => _rosterUnit_ => _equippedStatMod_

### statModSet
Contains details on mod sets.\
Used for getting stat calculations and requirements for mod sets.
>**Identifier:** _id_\
>**Reference ID:** _setId_\
>**Referenced in:**\
>&nbsp;&nbsp;`statMod`\
>&nbsp;&nbsp;`mysteryStatMod`\
>**Reference ID:** _modSetId_\
>**Referenced in:** `modRecommendation` => _setRecommendation_

### statProgression
Contains a list of all stat tables for units.\
Used for calculating unit stats at different gear tiers and rarity.
>**Identifier:** _id_\
>**Reference ID:** _statProgressionId_\
>**Referenced in:** `units`

### table
Contains lists of various tables.\
Used for a lot of things such as defining Territory Battle points per wave, stat calculations, mod slicing, league promotions (OUTDATED), crew rating calculations, and galactic power calculations.
>**Identifier:** _id_\
>**Reference ID:** _tierUpRecipeTableId_\
>**Referenced in:** `statMod`\
>**Reference ID:** _encounterRewardTableId_\
>**Referenced in:** `territoryBattleDefinition`

### targetingSet
Contains a list of targeting settings.\
Used for determining ai attack functionality.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### territoryBattleDefinition
Contains detailed information on Territory Battles.\
Used for defining structure and functionality and displaying information for Territory Battles including rewards, requirements, enemy information, points needed for stars, and all information that is used in the in-game Territory Battles screens. _Note: This does not contain any platoon information as those are set on the server side.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `campaign` => _id_

### territoryTournamentDailyRewardTable
Contains a list of daily crystals rewarded at each Grand Arena League and Division ranking.\
Used for showing daily crystal rewards by League and Division.
>**Identifier:** _league_ & _division_ within _row_\
>**Reference ID:** _league_ & _division_\
>**Referenced in:** `seasonRewardTable` => _key_

### territoryTournamentDefinition
Contains details for each Grand Arena. This also contains information on the older version of Grand Arena. The new version uses the string `_ga2_` in the id.\
Used to define functionality for each round including assets, durations, limits, zone definitions, and points.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `seasonDefinition`\
>**Reference ID:** _seasonId_\
>**Referenced in:** [/player endpoint](Player-Data) => _seasonStatus_

### territoryTournamentDivisionDefinition
Contains a list of divisions for Grand Arena.\
Used for converting the division id into the in-game displayed division.
>**Identifier:** _id_\
>**Reference ID:** _divisionId_\
>**Referenced in:** `seasonDefinition` => _divisionSkillBoundary_\
>**Referenced in:** [/player endpoint](Player-Data) => _playerRankStatus_\
>**Reference ID:** _division_\
>**Referenced in:**\
>&nbsp;&nbsp;`seasonRewardTable` => _key_\
>&nbsp;&nbsp;`territoryTournamentDailyRewardTable` => _row_

### territoryTournamentLeagueDefinition
Contains a list of leagues for Grand Arena.\
Used for getting assets and converting the league id into the rank or the rank into the id.
>**Identifier:** _id_\
>**Reference ID:** _leagueId_\
>**Referenced in:**\
>&nbsp;&nbsp;`seasonDefinition` => _divisionSkillBoundary_\
>&nbsp;&nbsp;[/player endpoint](Player-Data) => _playerRankStatus_
>
>**Identifier:** _rank_\
>**Reference ID:** _league_\
>**Referenced in:**\
>&nbsp;&nbsp;`seasonRewardTable` => _key_\
>&nbsp;&nbsp;`territoryTournamentDailyRewardTable` => _row_

### territoryWarDefinition
Contains details about Territory War.\
Used for defining structure and functionality of Territory Wars including rewards, points, zones, and granted abilities.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### timeZoneChangeConfig
Contains information about player's time zones.\
Used for functionality and defintion of time zones and rules for adjusting them.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### unitGuideDefinition
Contains detailed information on all Journey Guide units.\
Used for getting assets and information about the Journey Guide events.
>**Identifier:** _activityId_\
>**Reference ID:** _id_\
>**Referenced in:** `campaign` => _campaignNode_\
>**Reference ID:** _campaignId_\
>**Referenced in:** `material` => _missionIdentifier_

### unitGuideLayout
Contains information on the Journey Guide.\
Used for defining the layout structure of the Journey Guide.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### units
Contains all playable units in the game including non-playable characters at each rarity and various difficulties.\
Used for defining everything about units including stats, skills, crew, recommended mods, recommended teams, and categories.
>**Identifier:** _baseId_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`galacticBundle` => _unitUpgrade_\
>&nbsp;&nbsp;`requirement` => _requirementItem_\
>&nbsp;&nbsp;`campaign` => _baseEnemyItem_\
>&nbsp;&nbsp;`campaign` => _mandatoryRosterUnit_\
>**Reference ID:** _unitBaseId_\
>**Referenced in:** `unitGuideDefinition`\
>**Reference ID:** _unitDefId_\
>**Referenced in:** `recommendedSquad`\
>**Reference ID:** _unitGuideId_\
>**Referenced in:** `unitGuideLayout`
>
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`recipe` => _result_\
>&nbsp;&nbsp;`requirement` => _requirementItem_\
>&nbsp;&nbsp;`recommendedSquad` => _requirementItem_\
>**Reference ID:** _unitDefReference_\
>**Referenced in:** `material`\
>**Reference ID:** _definitionId_\
>**Referenced in:** [/player endpoint](Player-Data)

### unlockAnnouncementDefinition
Contains a list of features in the game.\
Used for announcing when a player unlocks certain features within the game such as allies, guilds, and mods.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### warDefinition
Contains information about Galactic War.\
Used for functionality of Galacitc War.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### xpTable
Contains lists of information related to leveling up various things in the game.\
Used for getting experience tables for leveling up mods and units. Also contains information used for calculating crew rating and galactic power.
>**Identifier:** _id_\
>**Reference ID:** _xpTableId_\
>**Referenced in:** `units`\
>**Reference ID:** _levelTableId_\
>**Referenced in:** `statMod`

### Items List
```json
{
    "all": "-1",
    "category": "1",
    "unlockAnnouncementDefinition": "2",
    "skill": "4",
    "equipment": "8",
    "effect": "16",
    "xpTable": "32",
    "table": "32",
    "battleEnvironments": "64",
    "eventSampling": "128",
    "targetingSet": "256",
    "requirement": "512",
    "powerUpBundle": "1024",
    "guildBanner": "2048",
    "battleTargetingRule": "4096",
    "persistentVfx": "8192",
    "material": "16384",
    "playerTitle": "32768",
    "playerPortrait": "65536",
    "timeZoneChangeConfig": "131072",
    "environmentCollection": "262144",
    "effectIconPriority": "524288",
    "socialStatus": "1048576",
    "ability": "2097152",
    "statProgression": "4194304",
    "challenge": "8388608",
    "challengeStyle": "8388608",
    "warDefinition": "16777216",
    "statModSet": "33554432",
    "statMod": "33554432",
    "recipe": "67108864",
    "modRecommendation": "134217728",
    "scavengerConversionSet": "268435456",
    "raidConfig": "536870912",
    "guildRaid": "536870912",
    "guildExchangeItem": "536870912",
    "territoryBattleDefinition": "536870912",
    "territoryWarDefinition": "536870912",
    "starterGuild": "536870912",
    "territoryTournamentDefinition": "536870912",
    "seasonDefinition": "536870912",
    "seasonLeagueDefinition": "536870912",
    "seasonDivisionDefinition": "536870912",
    "seasonRewardTable": "536870912",
    "territoryTournamentLeagueDefinition": "536870912",
    "territoryTournamentDivisionDefinition": "536870912",
    "savedSquadConfig": "536870912",
    "guildRaidGlobalConfig": "536870912",
    "mysteryBox": "1073741824",
    "mysteryStatMod": "1073741824",
    "cooldown": "2147483648",
    "dailyActionCap": "4294967296",
    "energyReward": "8589934592",
    "unitGuideDefinition": "17179869184",
    "galacticBundle": "34359738368",
    "linkedStoreItem": "34359738368",
    "relicTierDefinition": "68719476736",
    "units": "137438953472",
    "campaign": "274877906944",
    "conquestDefinition": "549755813888",
    "conquestMission": "549755813888",
    "artifactDefinition": "549755813888",
    "consumableDefinition": "549755813888",
    "consumableType": "549755813888",
    "artifactTierDefinition": "549755813888",
    "consumableTierDefinition": "549755813888",
    "abilityDecisionTrees": "1099511627776",
    "recommendedSquad": "2199023255552",
    "unitGuideLayout": "4398046511104",
    "dailyLoginRewardDefinition": "8796093022208",
    "calendarCategoryDefinition": "17592186044416",
    "territoryTournamentDailyRewardTable": "35184372088832",
    "datacronSet": "70368744177664",
    "datacronTemplate": "70368744177664",
    "datacronAffixTemplateSet": "70368744177664",
    "datacronHelpEntry": "70368744177664",
    "displayableEnemy": "140737488355328",
    "episodeDefinitions": "281474976710656",
    "lightspeedToken": "1125899906842624",
    "eraDefinition": "2251799813685248"
}
```