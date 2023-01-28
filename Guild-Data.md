## Table of Contents
1. [Getting the guild data](#getting-the-guild-data)
2. [Returned guild data](#returned-guild-data)
2. [getGuilds Endpoint](#getGuilds-endpoint)

## Getting the guild data
To retrieve guild data from the api you will need to use the `/guild` endpoint. You will need to have the guild id in order to locate and return the guild profile. There are two ways to find the guild id; grabbing the <i>"guildId"</i> from either the [/player](Player-Data) endpoint or finding the guild using the [/getGuilds endpoint](Guild-Data#getGuilds-endpoint).  

Once you have the guild id the request body will look like this:

```json
{
  "payload":{
        "guildId": "jrl9Q-_CRDGdMyNjTQH1rQ",
        "includeRecentActivityInfo": true
  },
  "enums": false
}
```
**`includeRecentActivityInfo`**\
Specifies whether you want more details on member and event activity within the guild. Selecting false will return a smaller payload for those looking to just get a list of player ids for each member so they can get their rosters, while true will return the most recent activity for gear donations, daily activities contributions, raid ticket contributions, raid contribution, and territory war contributions.


## Returned guild data
The returned data will look similar to this:
<pre>
{
  "member": [],
  "inviteStatus": [],
  "raidStatus": [],
  "raidResult": [],
  "territoryBattleStatus": [],
  "guildEvents": [],
  "territoryBattleResult": [],
  "territoryWarStatus": [],
  "roomAvailable": [],
  "arcadeRaidStatus": [],
  "stat": [],
  "recentRaidResult": [],
  "recentTerritoryWarResult": [],
  "profile": {},
  "inventory": null,
  "progress": null,
  "nextChallengeRefresh": ""
}
</pre>
**`member`**: List of each member in the guild with brief details about them. See [below](Guild-Data#member-data) for details.\
**`inviteStatus`**: Currently not returned.\
**`raidStatus`**: Currently not returned.\
**`raidResult`**: Currently not returned.\
**`territoryBattleStatus`**: Currently not returned.\
**`guildEvents`**: Currently not returned.\
**`territoryBattleResult`**: Currently not returned.\
**`territoryWarStatus`**: Currently not returned.\
**`roomAvailable`**: Currently not returned.\
**`arcadeRaidStatus`**: Currently not returned.\
**`stat`**: Currently not returned.\
**`recentRaidResult`**: List containing information for the last attempt for each raid. See [below](Guild-Data#raid-data) for details.\
**`recentTerritoryWarResult`**: List of the past 8 Territory Wars with details on your guild sccore, opponents guild score, and the amount of total Galactic Power from all signed up members.\
**`profile`**: Object containing details about the guild. See [below](Guild-Data#profile-data) for details.\
**`inventory`**: Currently not returned.\
**`progress`**: Currently not returned.\
**`nextChallengesRefresh`**: The guild reset time for Guild Activities.\

### Member data
The returned data will look similar to this:
<pre>
{
  "memberContribution": [],
  "seasonStatus": [],
  "playerId": "p5dB_6irTVuIWWUoTky3qT",
  "playerName": "Kidori",
  "playerLevel": 85,
  "memberLevel": 3,
  "guildXp": 0,
  "lastActivityTime": "1674843042000",
  "squadPower": 206096,
  "guildJoinTime": "1611264476",
  "galacticPower": "4324722",
  "playerTitle": "PLAYERTITLE_SEPARATIST_COMMANDER",
  "playerPortrait": "PLAYERPORTRAIT_SMUG3",
  "lifetimeSeasonScore": "978389",
  "leagueId": "CARBONITE"
}
</pre>
**`memberContribution`**: Details about the member's most recent contribution to donations, raid tickets, and guild activities and their lifetime values.\
**Type**: 
- 1 = Guild Activities (Guild Tokens Contributed)
- 2 = Raid Tickets
- 3 = Gear Dontations

**`seasonStatus`**: A list of the last three Grand Arena seasons that contains information about start and end times, points, league, and division.\ 
**`playerId`**: The player's assigned GUID.\ 
**`playerName`**: The player's in-game name.\ 
**`playerLevel`**: The player's level.\ 
**`memberLevel`**: The current rank of the player within the guild.\ 
**`guildXp`**: Not currently used or returned.\ 
**`lastActivityTime`**: The [epoch time](https://www.epochconverter.com/) in seconds that the player last logged into the game.\ 
**`squadPower`**: The total Galactic Power of the member's Squad Arena team.\ 
**`guildJoinTime`**: The [epoch time](https://www.epochconverter.com/) in seconds that the player joined the guild.\ 
**`galacticPower`**: The total Galactic Power of all units the member has.\ 
**`playerTitle`**: The player's selected in-game title.\ 
**`playerPortrait`**: The player's selected in-game portrait.\ 
**`lifetimeSeasonScore`**: The lifetime GAC score for the player. This is no longer used as the old GAC system no longer exists.\ 
**`leagueId`**: The name of the current GAC league the member is in.

### Profile Data
To be added

### Raid data
To be added

## getGuilds endpoint
To be added