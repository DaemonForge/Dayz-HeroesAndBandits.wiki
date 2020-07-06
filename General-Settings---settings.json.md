```Javascript
{
    "ConfigVersion": "4", //Config Version do not change
    "Mode": 0,  //Humanity/Affinity mode currently only mod 0 works
    "NotificationMessageTime": 15, //How long kill feed and suicide feed notification will stay on the page
    "KillFeed": 1, // 1 Enabled|0 Disabled  If enabled this will show a kill feed using system notifications
    "SucideFeed": 0, // 1 Enabled|0 Disabled  If enabled this will show a suicide feed using system notifications
    "KillFeedMessageColor": [ 200, 250, 0, 100 ], //The Color for Killfeed and Sucide fee notifications
    "CommandPrefix": "/", // This is the prefix for the humanity and stat commands must be only one letter/symbol 
    "AllowStatCommand": 1, // 1 Enabled|0 Disabled   If enabled it will allow players to use the /stat command
    "AllowHumanityCommand": 1, // 1 Enabled|0 Disabled   If enabled it will allow players to use the /humanity command
    "AllowGUI": 1, // 1 Enabled|0 Disabled   If enabled it will alow players to open the GUI
    "GUIHeading": "#HAB_TITLE",   // This is the Heading for the Heroes and Bandits GUI, default is Heroes and Bandits in one of the supported languages 
    "HideKillsInGUI": 0, // 1 Enabled|0 Disabled   If enabled this hide Kills in the GUI
    "ExceptionLogs": 1, // 1 Enabled|0 Disabled   If enabled this will place Exception Logs in the Script.log
    "VerboseLogs": 0, // 1 Enabled|0 Disabled   If enabled this will place Verbose Logs in the Script.log good for trouble shooting why a zone might not be working
    "DebugLogs": 0, // 1 Enabled|0 Disabled   If enabled this will place Debug Logs in the Script.log good for developers trying to mod my mod
    "BambiSkins": [    //These are the list of skins for Bambis to be returned by the [Get Player Skin Command](https://github.com/daemonforge/Dayz-HeroesAndBandits/wiki/Helper-Functions-for-init.c#get-player-skin)
        "SurvivorM_Boris",
        "SurvivorM_Hassan",
        "SurvivorF_Frida",
        "SurvivorM_Jose",
        "SurvivorM_Cyril",
        "SurvivorF_Gabi"
    ],
    "HeroSkins": [     //These are the list of skins for Heroes to be returned by the [Get Player Skin Command](https://github.com/daemonforge/Dayz-HeroesAndBandits/wiki/Helper-Functions-for-init.c#get-player-skin)
        "SurvivorM_Indar",
        "SurvivorM_Lewis",
        "SurvivorF_Linda",
        "SurvivorM_Taiki",
        "SurvivorM_Mirek",
        "SurvivorM_Oliver",
        "SurvivorF_Irena",
        "SurvivorF_Judy",
        "SurvivorF_Keiko",
        "SurvivorM_Niki",
        "SurvivorM_Rolf"
    ],
    "BanditSkins": [     //These are the list of skins for Bandits to be returned by the [Get Player Skin Command](https://github.com/daemonforge/Dayz-HeroesAndBandits/wiki/Helper-Functions-for-init.c#get-player-skin)
        "SurvivorM_Peter",
        "SurvivorM_Kaito",
        "SurvivorF_Naomi",
        "SurvivorM_Francis",
        "SurvivorM_Elias",
        "SurvivorM_Manua",
        "SurvivorM_Denis",
        "SurvivorM_Quinn",
        "SurvivorM_Guo",
        "SurvivorM_Seth",
        "SurvivorF_Maria",
        "SurvivorF_Eva",
        "SurvivorF_Helga"
    ]
}
```