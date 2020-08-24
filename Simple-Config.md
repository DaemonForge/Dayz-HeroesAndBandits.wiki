# Simple Config
## This is a work in progress
This is what I am calling the simple config it is meant to help new server owners use my mod without having to be overwhelmed with all the complex settings, or a nice way for those to get started with the basics of the config.

### ConfigVersion
Current Default: `"ConfigVersion": "5"`
This setting should not be changed this is what I use to help ensure the mod auto-updates the config values every time I update
### UseSimple
Current Default: `"UseSimple": 1,`
This is how you tell the mod to either use the simple config or use the advanced configs 
- `1` It will use the simple config file to load
- `0` It will use the Advanced configs (if the advanced configs are not created yet it will create them as default values)
- `2` This will convert your simple configs into advanced configs and also change the UseSimple to 0 so don't change this back to 2 unless you want to overwrite you advanced configs with the values in the default config
### KillFeed
Current Default" `"KillFeed": 1,`
This is a kill feed that notifies all players using the default notification system and provides you with a killfeed with the killer's affinity stated, also allows keeps track of if the killer was a guard
- `1` Enableds the Killfeed
- `0` Disables the Killfeed
### SucideFeed
Current Default" `"SucideFeed": 1,`
This is a suicide feed notifying all players using the default notification system when a player kills them selfs
- `1` Enableds the SucideFeed
- `0` Disables the SucideFeed
### BanditCanRemoveMask
Current Default" `"BanditCanRemoveMask": 0,`
This setting allows or prevents Bandits from removing their masks, this allows ensuring that a mask from **BanditMasks** setting is auto attached to the player when their affinity changes or when they fresh spawn. 
- Make sure to have a list of masks in the **BanditMasks**
- `1` Allows Bandits to remove their masks
- `0` Prevent Bandits from removing their masks
### BanditCanRemoveArmBand
Current Default" `"BanditCanRemoveArmBand": 1,`
This setting allows or prevents Bandits from removing their Armbands, this allows ensuring that an Armband from **BanditArmBands** setting is auto attached to the player when their affinity changes or when they fresh spawn. 
- Make sure to have a list of masks in the **BanditArmBands**
- `1` Allows Bandits to remove their ArmBands
- `0` Prevent Bandits from removing their ArmBands
### BanditMasks
Current Default Value:
```json
"BanditMasks": [
        "BandanaMask_RedPattern",
        "BandanaMask_BlackPattern",
        "BandanaMask_CamoPattern",
        "BandanaMask_GreenPattern",
        "BandanaMask_PolkaPattern"
]
```
This setting is a list of all the valid masks for bandits, these masks will also auto blocked from any other affinity from equipping them.
### BanditArmBands
Current Default Value: `"BanditMasks": []`
This setting is a list of all the valid armbands for bandits, these masks will also auto blocked from any other affinity from equipping them.
### HeroCanRemoveMask
Current Default" `"HeroCanRemoveMask": 1,`
This setting allows or prevents Heroes from removing their masks, this allows ensuring that a mask from **HeroMasks** setting is auto attached to the player when their affinity changes or when they fresh spawn. 
- Make sure to have a list of masks in the **HeroMasks**
- `1` Allows Heroes to remove their masks
- `0` Prevent Heroes from removing their masks
### HeroCanRemoveArmBand
Current Default" `"HeroCanRemoveArmBand": 1,`
This setting allows or prevents Heroes from removing their Armbands, this allows ensuring that an Armband from **HeroArmBands** setting is auto attached to the player when their affinity changes or when they fresh spawn. 
- Make sure to have a list of masks in the **HeroArmBands**
- `1` Allows Heroes to remove their ArmBands
- `0` Prevent Heroes from removing their ArmBands
### HeroMasks
Current Default Value: `"HeroMasks": []`
This setting is a list of all the valid masks for heroes these armbands will also auto blocked from any other affinity from equipping them.
### HeroArmBands
This setting is a list of all the valid armbands for heroes these armbands will also auto blocked from any other affinity from equipping them.
### HeroOnlyItems
This is a list of items that only Heroes will be able to equip or put in their hands
### BanditOnlyItems
This is a list of items that only Bandits will be able to equip or put in their hands
### Expansion_EnableIconOnPlayerTag
This requires expansion, 
### Levels
Current Default Value
```json
"Levels": [
        {
            "Name": "Hero Lv5",
            "Humanity": 50001
        },
        {
            "Name": "Hero Lv4",
            "Humanity": 20001
        },
        {
            "Name": "Hero Lv3",
            "Humanity": 12001
        },
        {
            "Name": "Hero Lv2",
            "Humanity": 4001
        },
        {
            "Name": "Hero Lv1",
            "Humanity": 1001
        },
        {
            "Name": "Bambi",
            "Humanity": 0
        },
        {
            "Name": "Bandit Lv1",
            "Humanity": -1001
        },
        {
            "Name": "Bandit Lv2",
            "Humanity": -4001
        },
        {
            "Name": "Bandit Lv3",
            "Humanity": -12001
        },
        {
            "Name": "Bandit Lv4",
            "Humanity": -20001
        },
        {
            "Name": "Bandit Lv5",
            "Humanity": -50001
        }
    ]
```
These are the levels, you can change the names or the Humanity required to reach those levels, but in the simple config you must have an equal number of Hero and Bandit levels and no more of 5 for each, and must have 1 Bambi Level set at 0 if you want more customization on the levels then you must use the advanced configs.
### Actions
Default Value
```json
    "Actions": [
        {
            "Name": "ZombieKill",
            "Humanity": 5
        },
        {
            "Name": "heroSucide",
            "Humanity": -100
        },
        {
            "Name": "banditSucide",
            "Humanity": 100
        },
        {
            "Name": "heroVshero",
            "Humanity": -150
        },
        {
            "Name": "heroVsbambi",
            "Humanity": -300
        },
        {
            "Name": "heroVsbandit",
            "Humanity": 250
        },
        {
            "Name": "banditVshero",
            "Humanity": -250
        },
        {
            "Name": "banditVsbambi",
            "Humanity": -125
        },
        {
            "Name": "banditVsbandit",
            "Humanity": -150
        },
        {
            "Name": "bambiVshero",
            "Humanity": -250
        },
        {
            "Name": "bambiVsbambi",
            "Humanity": -100
        },
        {
            "Name": "bambiVsbandit",
            "Humanity": 300
        },
        {
            "Name": "CombinationLockRaid",
            "Humanity": -150
        },
        {
            "Name": "FencePartRaid",
            "Humanity": -50
        },
        {
            "Name": "WatchtowerPartRaid",
            "Humanity": -30
        },
        {
            "Name": "MedicBandagePlayer",
            "Humanity": 50
        },
        {
            "Name": "MedicGiveBlood",
            "Humanity": 25
        },
        {
            "Name": "MedicGiveSaline",
            "Humanity": 25
        },
        {
            "Name": "MedicGiveCPR",
            "Humanity": 75
        },
        {
            "Name": "MedicFeedTetracycline",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedPainkiller",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedCharcoal",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedVitamin",
            "Humanity": 10
        }
    ]
```
These are the list of actions and how much humanity it will give or remove

The ones for Expansion are
```json
,
        {
            "Name": "ExpansionWall6x3Raid",
            "Humanity": -150
        {
            "Name": "ExpansionRamp6x1_5x6Raid",
            "Humanity": -150
        {
            "Name": "ExpansionRamp3x1_5x6Raid",
            "Humanity": -150
        {
            "Name": "ExpansionStairS1_5x3x3Raid",
            "Humanity": -150
        {
            "Name": "ExpansionFloor_6x6Raid",
            "Humanity": -150
        {
            "Name": "ExpansionFloor_3x3Raid",
            "Humanity": -150
        {
            "Name": "ExpansionFloor_3x6Raid",
            "Humanity": -150
        {
            "Name": "ExpansionSafeMiniRaid",
            "Humanity": -100
        {
            "Name": "ExpansionSafeMediumRaid",
            "Humanity": -150
        {
            "Name": "ExpansionSafeLargeRaid",
            "Humanity": -200
        }
```
### Simple Zones
Default Values
```json
    "Zones": [
        {
            "Name": "Default Zone",
            "X": 11250,
            "Z": 4300,
            "Radius": 60,
            "MinHumanity": -1000,
            "MaxHumanity": 1000,
            "WelcomeMessage": "Welcome to the Default Zone",
            "WarningMessage": "!!Warning!! you are about to enter Default Zone if you continue you will be shot!",
            "OverrideSafeZone": 0,
            "GodModPlayers": 0,
            "PreventWeaponRaise": 0,
            "PreventActions": 0,
            "PreventTrade": 0,
            "KillAggressors": 0,
            "RespawnTimer": 600,
            "GuardDifficulty": 5,
            "Guards": [
                {
                    "X": 11250,
                    "Y": 290.2,
                    "Z": 4300,
                    "Orientation": 0,
                    "Skin": "SurvivorM_Hassan",
                    "WeaponInHands": "",
                    "WeaponInHandsAttachments": [
                        "M4_RISHndgrd",
                        "M4_OEBttstck",
                        "M68Optic"
                    ],
                    "GuardGear": [
                        "PlateCarrierVest",
                        "JungleBoots_Black",
                        "CargoPants_Black",
                        "M65Jacket_Black"
                    ]
                }
            ]
        }
    ]
```


Full Default Config
```javascript
{
    "ConfigVersion": "5",
    "UseSimple": 1,
    "KillFeed": 1,
    "SucideFeed": 0,
    "BanditCanRemoveMask": 0,
    "BanditCanRemoveArmBand": 1,
    "BanditMasks": [
        "BandanaMask_RedPattern",
        "BandanaMask_BlackPattern",
        "BandanaMask_CamoPattern",
        "BandanaMask_GreenPattern",
        "BandanaMask_PolkaPattern",
        "Bandana_Blue",
        "Bandana_Pink",
        "Bandana_Yellow"
    ],
    "BanditArmBands": [],
    "HeroCanRemoveMask": 1,
    "HeroCanRemoveArmBand": 1,
    "HeroMasks": [],
    "HeroArmBands": [],
    "HeroOnlyItems": [],
    "BanditOnlyItems": [],
    "Expansion_EnableIconOnPlayerTag": 1,
    "Levels": [
        {
            "Name": "Hero Lv5",
            "Humanity": 50001
        },
        {
            "Name": "Hero Lv4",
            "Humanity": 20001
        },
        {
            "Name": "Hero Lv3",
            "Humanity": 12001
        },
        {
            "Name": "Hero Lv2",
            "Humanity": 4001
        },
        {
            "Name": "Hero Lv1",
            "Humanity": 1001
        },
        {
            "Name": "Bambi",
            "Humanity": 0
        },
        {
            "Name": "Bandit Lv1",
            "Humanity": -1001
        },
        {
            "Name": "Bandit Lv2",
            "Humanity": -4001
        },
        {
            "Name": "Bandit Lv3",
            "Humanity": -12001
        },
        {
            "Name": "Bandit Lv4",
            "Humanity": -20001
        },
        {
            "Name": "Bandit Lv5",
            "Humanity": -50001
        }
    ],
    "Actions": [
        {
            "Name": "ZombieKill",
            "Humanity": 5
        },
        {
            "Name": "heroSucide",
            "Humanity": -100
        },
        {
            "Name": "banditSucide",
            "Humanity": 100
        },
        {
            "Name": "heroVshero",
            "Humanity": -150
        },
        {
            "Name": "heroVsbambi",
            "Humanity": -300
        },
        {
            "Name": "heroVsbandit",
            "Humanity": 250
        },
        {
            "Name": "banditVshero",
            "Humanity": -250
        },
        {
            "Name": "banditVsbambi",
            "Humanity": -125
        },
        {
            "Name": "banditVsbandit",
            "Humanity": -150
        },
        {
            "Name": "bambiVshero",
            "Humanity": -250
        },
        {
            "Name": "bambiVsbambi",
            "Humanity": -100
        },
        {
            "Name": "bambiVsbandit",
            "Humanity": 300
        },
        {
            "Name": "CombinationLockRaid",
            "Humanity": -150
        },
        {
            "Name": "FencePartRaid",
            "Humanity": -50
        },
        {
            "Name": "WatchtowerPartRaid",
            "Humanity": -30
        },
        {
            "Name": "MedicBandagePlayer",
            "Humanity": 50
        },
        {
            "Name": "MedicGiveBlood",
            "Humanity": 25
        },
        {
            "Name": "MedicGiveSaline",
            "Humanity": 25
        },
        {
            "Name": "MedicGiveCPR",
            "Humanity": 75
        },
        {
            "Name": "MedicFeedTetracycline",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedPainkiller",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedCharcoal",
            "Humanity": 15
        },
        {
            "Name": "MedicFeedVitamin",
            "Humanity": 10
        }
    ],
    "Zones": [
        {
            "Name": "Default Zone",
            "X": 11250,
            "Z": 4300,
            "Radius": 60,
            "MinHumanity": -1000,
            "MaxHumanity": 1000,
            "WelcomeMessage": "Welcome to the Default Zone",
            "WarningMessage": "!!Warning!! you are about to enter Default Zone if you continue you will be shot!",
            "OverrideSafeZone": 0,
            "GodModPlayers": 0,
            "PreventWeaponRaise": 0,
            "PreventActions": 0,
            "PreventTrade": 0,
            "KillAggressors": 0,
            "RespawnTimer": 600,
            "GuardDifficulty": 5,
            "Guards": [
                {
                    "X": 11250,
                    "Y": 290.2,
                    "Z": 4300,
                    "Orientation": 0,
                    "Skin": "SurvivorM_Hassan",
                    "WeaponInHands": "",
                    "WeaponInHandsAttachments": [
                        "M4_RISHndgrd",
                        "M4_OEBttstck",
                        "M68Optic"
                    ],
                    "GuardGear": [
                        "PlateCarrierVest",
                        "JungleBoots_Black",
                        "CargoPants_Black",
                        "M65Jacket_Black"
                    ]
                }
            ]
        }
    ]
}
```