# Simple Config
## This is a work in progress
This is what I am calling the simple config it is meant to help new server owners use my mod without having to be overwhelmed with all the complex settings, or a nice way for those to get started with the basics of the config.

### "ConfigVersion": "5",
### "UseSimple": 1,
### "KillFeed": 1,
### "SucideFeed": 0,
### "BanditCanRemoveMask": 0,
### "BanditCanRemoveArmBand": 1,
### "BanditMasks":
```json
[
        "BandanaMask_RedPattern",
        "BandanaMask_BlackPattern",
        "BandanaMask_CamoPattern",
        "BandanaMask_GreenPattern",
        "BandanaMask_PolkaPattern",
        "Bandana_Blue",
        "Bandana_Pink",
        "Bandana_Yellow"
]
```
### BanditArmBands [],
### "HeroCanRemoveMask": 1,
### "HeroCanRemoveArmBand": 1,
### "HeroMasks": [],
### "HeroArmBands": [],
### "HeroOnlyItems": [],
### "BanditOnlyItems": [],
### "Expansion_EnableIconOnPlayerTag": 1,
### "Levels": [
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