Raids consist of two sets of sections. One, the main raid description. Containing rules for the raid name and general conditions for triggering it. Secondly, every single mob to spawn in while raid is active, needs to be added and configured on its own.

Creating a raid therefore involves:

1. Add a raid section with general raid configuration

``` INI 
[YourRaidName]
Enabled=true
Name=MyRaid
... additional configuration
``` 

2. Add spawns to the raid event.
``` INI
[YourRaidName.Index]
Enabled=true
Name=Draugr Party Time
PrefabName=Draugr
MaxSpawned=500
... additional configuration
```

Repeat step 2, for additional spawns in the same raid event. Just make sure to increase the index every time.

For multiple raids, repeat from step 1.

## Supplemental raid file "custom_raids.supplemental.my_raid_name.cfg"

Exactly as for the main raid file (custom_raids.raids.cfg). This is simply to allow for easy splitting into multiple files, and for others to easily add new raids to Custom Raids.

# Raid Options

All settings are __optional__. Default values will be used for any setting missing. Though do be aware that it is not possible to override individual settings for existing raids, defaults will also be used in overrides, for any missing settings.

| Setting | Type | Default | Example | Description | Version |
| ------- | ---- | ------- | ------- | ----------- | ------- |
| Name | String | Deer Army | DoubleTroll | Name of event. Will override existing raid with same name | 1.0 |
| Enabled | bool | true | false | Enable/disable raid | 1.0 |
| Duration | float | 90 | 3600 | Duration of raid in seconds | 1.0 |
| StartMessage | String | Raid start | Incoming massacre! | Message shown on raid start | 1.0 |
| EndMessage | String | Raid done | This party is over! | Message shown on raid end | 1.0 |
| NearBaseOnly | bool | true | false | Spawn raid near base only | 1.3 |
| RequiredGlobalKeys | string | | defeated_bonemass, defeated_dragon | List of required global keys. Leave empty for no requirement | 1.0 |
| NotRequiredGlobalKeys | string | | defeated_bonemass, defeated_dragon | List of global keys disabling raid | 1.0 |
| RequireOneOfGlobalKeys | string | | defeated_bonemass, defeated_gdking | List of global keys of which one is required. Leave empty for no requirement.| 1.3 |
| PauseIfNoPlayerInArea | bool | true | false | Raid timer freezes when no players are nearby | 1.0 |
| ForceEnvironment | string | | Misty | Name of weather/environment to set during raid | 1.0 |
| ForceMusic | string | CombatEventL1 | CombatEventL2 | Name of music to play during raid | 1.0 |
| Random | bool | true | false | Sets whether raid is random or not. Eg. boss fights are raids, but not random | 1.0 |
| Biomes | string | | Meadows, BlackForest | List of biomes enabling raid. Leave empty for all allowed. | 1.1 |
| CanStartDuringDay | bool | true | false | Raid can start during daytime | 1.3 |
| CanStartDuringNight | bool | true | false | Raid can start during nighttime | 1.3 |
| Faction | string | Boss | ForestMonsters | Assign a single faction to all entities in raid. |  1.3 |
| RaidFrequency | float | 46 | 120 | Minutes between checks for this raid to run. 0 uses game default (46 minutes). This is only used if UseIndividualRaidChecks is set in general config. | 1.3 |
| RaidChance | float | 0 | 75 | Chance at each check for this raid to run. 0 uses game default (20%). This is only used if UseIndividualRaidChecks is set in general config | 1.3 |
| ConditionWorldAgeDaysMin | float | 0 | 10 | Minimum number of in-game days of the world, for this raid to be possible. | 1.3 |
| ConditionWorldAgeDaysMax | float | 0 | 100 | Maximum number of in-game days of the world, for this raid to be possible. 0 means no limit | 1.3 |
| ConditionDistanceToCenterMin | float | 0 | 1000 | Minimum distance to center for this raid to activate. | 1.3 |
| ConditionDistanceToCenterMax | float | 0 | 2000 | Maximum distance to center for this raid to activate. 0 means limitless. | 1.3 |
| ConditionAltitudeMin | float | -10000 | 5 | Minimum altitude for raid to activate | 1.5 |
| ConditionAltitudeMax | float | 10000 | 50 | Maximum altitude for raid to activate | 1.5 |
| ConditionMinPlayersNearby | int | 0 | 5 | Minimum players in area for raid to activate | 1.5 |
| ConditionMaxPlayersNearby | int | 0 | 3 | Maximum players in area for raid to activate. 0 means no limit | 1.5 |
| ConditionMinPlayersOnline | int | 0 | 10 | Minimum players online for raid to activate | 1.5 |
| ConditionMaxPlayersOnline | int | 0 | 2 | Maximum players online for raid to activate. 0 means no limit | 1.5 |

# Raid Spawn Options