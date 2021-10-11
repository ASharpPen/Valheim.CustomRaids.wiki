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

| Setting | Type | Default | Example | Description |
| ------- | ----- | ---- | ---- |
| Name | String | Deer Army | DoubleTroll | Name of event. Can be used to override existing raid with same name (I am looking at you, foresttrolls...) |
| Enabled | bool | true | false | Enable/disable raid |
| Duration | float | 90 | 3600 | Duration of raid in seconds |
| StartMessage | String | Raid start | Incoming massacre! | Message shown on raid start |
| EndMessage | String | Raid done | This party is over! | Message shown on raid end |
| NearBaseOnly | bool | true | false | Spawn raid near base only |
| RequiredGlobalKeys | string | | defeated_bonemass, defeated_dragon | List of required global keys. Leave empty for no requirement. |
| NotRequiredGlobalKeys | string | | defeated_bonemass, defeated_dragon | List of required global keys. Leave empty for no requirement. Not sure what it is used for. |
| RequireOneOfGlobalKeys | string | defeated_bonemass, defeated_gdking | Array (separate by ",") of global keys of which one is required. Leave empty for no requirement.
| PauseIfNoPlayerInArea | bool | true | |
| ForceEnvironment | string | Misty | Name of environment to set for raid |
| ForceMusic | string | CombatEventL1 | Name of music to set for raid |
| Random | bool | true | false | Sets whether raid is random or not. Eg. boss fights are raids, but not random |
| Biomes | string | | Array (separate by ",") of biomes. Leave empty for all allowed. |
| ConditionWorldAgeDaysMin | float | 10 | Minimum number of in-game days of the world, for this raid to be possible. | 
| ConditionWorldAgeDaysMax | float | 100 | Maximum number of in-game days of the world, for this raid to be possible. 0 means no limit |
| ConditionDistanceToCenterMin | float | 1000 | Minimum distance to center for this raid to activate. |
| ConditionDistanceToCenterMax | float | 2000 | Maximum distance to center for this raid to activate. 0 means limitless. |
| CanStartDuringDay | bool | true | Enable/toggle this raid activating during day. |
| CanStartDuringNight | bool | true | Enable/toggle this raid activating during night |
| Faction | string | Boss | Assign a faction to all entities in raid. |
| RaidFrequency | float | 46 | Minutes between checks for this raid to run. 0 uses game default (46 minutes). This is only used if UseIndividualRaidChecks is set in general config. |
| RaidChance | float | 20 | Chance at each check for this raid to run. 0 uses game default (20%). This is only used if UseIndividualRaidChecks is set in general config. |


# Raid Spawn Options