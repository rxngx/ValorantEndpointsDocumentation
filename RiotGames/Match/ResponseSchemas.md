# Match response schemas

Field names and types below follow Riot's [VAL-MATCH-V1](https://developer.riotgames.com/apis#val-match-v1) and [VAL-CONSOLE-MATCH-V1](https://developer.riotgames.com/apis#val-console-match-v1) references. These DTOs describe documented fields; Riot may omit empty values from a response.

## Shared response structure

Both match-by-ID operations return a `MatchDto`.

| Field | Type |
| --- | --- |
| `matchInfo` | `MatchInfoDto` |
| `players` | `PlayerDto[]` |
| `coaches` | `CoachDto[]` |
| `teams` | `TeamDto[]` |
| `roundResults` | `RoundResultDto[]` |

### Standard VAL-MATCH-V1 `MatchInfoDto`

| Field | Type |
| --- | --- |
| `matchId` | string |
| `mapId` | string |
| `gameVersion` | string |
| `gameLengthMillis` | int |
| `region` | string |
| `gameStartMillis` | long |
| `provisioningFlowId` | string |
| `isCompleted` | boolean |
| `customGameName` | string |
| `queueId` | string |
| `gameMode` | string |
| `isRanked` | boolean |
| `seasonId` | string |
| `premierMatchInfo` | `PremierMatchDto[]` |

The Riot reference lists `PremierMatchDto` as a type but does not expose its fields in the current rendered schema.

### VAL-CONSOLE-MATCH-V1 `MatchInfoDto`

| Field | Type |
| --- | --- |
| `matchId` | string |
| `mapId` | string |
| `gameLengthMillis` | int |
| `gameStartMillis` | long |
| `provisioningFlowId` | string |
| `isCompleted` | boolean |
| `customGameName` | string |
| `queueId` | string |
| `gameMode` | string |
| `isRanked` | boolean |
| `seasonId` | string |

### Standard VAL-MATCH-V1 `PlayerDto`

| Field | Type |
| --- | --- |
| `puuid` | string |
| `gameName` | string |
| `tagLine` | string |
| `teamId` | string |
| `partyId` | string |
| `characterId` | string |
| `stats` | `PlayerStatsDto` |
| `competitiveTier` | int |
| `isObserver` | boolean |
| `playerCard` | string |
| `playerTitle` | string |
| `accountLevel` | int |

### VAL-CONSOLE-MATCH-V1 `PlayerDto`

| Field | Type |
| --- | --- |
| `puuid` | string |
| `gameName` | string |
| `tagLine` | string |
| `teamId` | string |
| `partyId` | string |
| `characterId` | string |
| `stats` | `PlayerStatsDto` |
| `competitiveTier` | int |
| `playerCard` | string |
| `playerTitle` | string |

### Shared player and team DTOs

#### `PlayerStatsDto`

| Field | Type |
| --- | --- |
| `score` | int |
| `roundsPlayed` | int |
| `kills` | int |
| `deaths` | int |
| `assists` | int |
| `playtimeMillis` | int |
| `abilityCasts` | `AbilityCastsDto` |

#### `AbilityCastsDto`

| Field | Type |
| --- | --- |
| `grenadeCasts` | int |
| `ability1Casts` | int |
| `ability2Casts` | int |
| `ultimateCasts` | int |

#### `CoachDto`

| Field | Type |
| --- | --- |
| `puuid` | string |
| `teamId` | string |

#### `TeamDto`

| Field | Type | Notes |
| --- | --- | --- |
| `teamId` | string | An arbitrary team identifier; can be `Red`/`Blue` in bomb modes or a player's PUUID in deathmatch. |
| `won` | boolean | |
| `roundsPlayed` | int | |
| `roundsWon` | int | |
| `numPoints` | int | Team points; in deathmatch, number of kills. |

### Shared round DTOs

#### `RoundResultDto`

The `winningTeamRole` field is documented for standard VAL-MATCH-V1, but not for VAL-CONSOLE-MATCH-V1.

| Field | Type |
| --- | --- |
| `roundNum` | int |
| `roundResult` | string |
| `roundCeremony` | string |
| `winningTeam` | string |
| `winningTeamRole` | string (standard VAL-MATCH-V1 only) |
| `bombPlanter` | string (player PUUID) |
| `bombDefuser` | string (player PUUID) |
| `plantRoundTime` | int |
| `plantPlayerLocations` | `PlayerLocationsDto[]` |
| `plantLocation` | `LocationDto` |
| `plantSite` | string |
| `defuseRoundTime` | int |
| `defusePlayerLocations` | `PlayerLocationsDto[]` |
| `defuseLocation` | `LocationDto` |
| `playerStats` | `PlayerRoundStatsDto[]` |
| `roundResultCode` | string |

#### `PlayerLocationsDto`

| Field | Type |
| --- | --- |
| `puuid` | string |
| `viewRadians` | float |
| `location` | `LocationDto` |

#### `LocationDto`

| Field | Type |
| --- | --- |
| `x` | int |
| `y` | int |

#### `PlayerRoundStatsDto`

| Field | Type |
| --- | --- |
| `puuid` | string |
| `kills` | `KillDto[]` |
| `damage` | `DamageDto[]` |
| `score` | int |
| `economy` | `EconomyDto` |
| `ability` | `AbilityDto` |

#### `KillDto`

| Field | Type | Notes |
| --- | --- | --- |
| `timeSinceGameStartMillis` | int | |
| `timeSinceRoundStartMillis` | int | |
| `killer` | string | Player PUUID. |
| `victim` | string | Player PUUID. |
| `victimLocation` | `LocationDto` | |
| `assistants` | string[] | List of player PUUIDs. |
| `playerLocations` | `PlayerLocationsDto[]` | |
| `finishingDamage` | `FinishingDamageDto` | |

#### `FinishingDamageDto`

| Field | Type |
| --- | --- |
| `damageType` | string |
| `damageItem` | string |
| `isSecondaryFireMode` | boolean |

#### `DamageDto`

| Field | Type | Notes |
| --- | --- | --- |
| `receiver` | string | Player PUUID. |
| `damage` | int | |
| `legshots` | int | |
| `bodyshots` | int | |
| `headshots` | int | |

#### `EconomyDto`

| Field | Type |
| --- | --- |
| `loadoutValue` | int |
| `weapon` | string |
| `armor` | string |
| `remaining` | int |
| `spent` | int |

#### `AbilityDto`

| Field | Type |
| --- | --- |
| `grenadeEffects` | string |
| `ability1Effects` | string |
| `ability2Effects` | string |
| `ultimateEffects` | string |

## Matchlist response schemas

VAL-MATCH-V1 and VAL-CONSOLE-MATCH-V1 matchlist operations return `MatchlistDto`.

| DTO | Field | Type |
| --- | --- | --- |
| `MatchlistDto` | `puuid` | string |
| `MatchlistDto` | `history` | `MatchlistEntryDto[]` |
| `MatchlistEntryDto` | `matchId` | string |
| `MatchlistEntryDto` | `gameStartTimeMillis` | long |
| `MatchlistEntryDto` | `queueId` | string |

## Recent matches response schema

VAL-MATCH-V1 and VAL-CONSOLE-MATCH-V1 recent-match operations return `RecentMatchesDto`.

| Field | Type |
| --- | --- |
| `currentTime` | long |
| `matchIds` | string[] |
