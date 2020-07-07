Zones can be used in many ways, including PVE server to keep PvP player away from PvE Players.

If you don't want zones you can just remove zones from the list/array, and sub-zones use the same object as parents you can have as many sub-zones and sub-sub-zones as you want theoretically you can have almost unlimited sub zones but there is a JSON file limit of 64KB and nothing past 3 tiers of sub zones has been tested.

Sub Zones are only checked if the player is in the parent zone this is to help with performance if a Sub Zone clips a parent zone the part of the zone out side the parent zone will not count as a zone

Also it is important that zones at the same tier do not overlap if they do it may cause issues with warnings and kill zones.

```Javascript
{
    "ConfigVersion": "4",   //Config Version do not change
    "ZoneCheckTimer": 3,    //How often the mod will check for players entering the zones, for smaller if less than 1 it will disable checks all together
    "WarningMessageColor": [ 200, 255, 0, 0 ],   //Color for the warning message
    "NotificationMessageTime": 15,   // Ammount of time in seconds that the Zone Notifications will stay on the screen
    "WarningMessageImagePath": "HeroesAndBandits/gui/images/DeathWarning.paa",   // The Warning notification image
    "Zones": [  //List of zones
        {
            "Name": "Default Zone", //Name of the zone
            "X": 11250,   // The X cord for the zone
            "Z": 4300,   // The Z cord for the zone
            "WarningRadius": 75,   // This is the radius at which players will be warned at and god mode will be given to the players if god mode players are enabled (Must be larger than the kill radius)
            "KillRadius": 50,  // This is the radius for the kill zone
            "MinHumanity": -1000,  //This is the minimum humanity players must have to be allowed inside a zone (-1 is no minimum)
            "MaxHumanity": 1000,  //This is the maximum humanity players must have to be allowed inside a zone 
            "ShowWarningMsg": 1,    // 1 Enabled|0 Disabled  If enabled this will give a player with invalid humanity a warning message
            "WarningMessage": "!!Warning!! you are about to enter Default Zone if you continue you will be shot!",  //This is the warning message to give players
            "ShowWelcomeMsg": 0,    // 1 Enabled|0 Disabled  If enabled this will give a player with valid humanity a welcome message
            "WelcomeMessage": "Welcome to the Default Zone",  //This is the welcome message to give players
            "WelcomeIcon": "HeroesAndBandits/gui/images/BambiNotification.paa",   //This is the icon for the notification for the welcome message
            "WelcomeMessageColor": [ 200, 0, 200, 200 ],  //This is the color for the Welcome message notification 
            "OverrideSafeZone": 0, // 1 Enabled|0 Disabled  If enabled this will override any safe zones for the kill radius
            "GodModPlayers": 0,    // 1 Enabled|0 Disabled  If enabled this will give god mod to any players with valid humanity when they enter the zone
            "Guards": [   //This is a list of guards to spawn in for the zone
                {
                    "X": 11250,  
                    "Y": 290.2,
                    "Z": 4300,
                    "Orientation": 0,
                    "Skin": "SurvivorF_Helga",
                    "WeaponInHands": "M4A1",
                    "WeaponInHandsMag": "Mag_STANAGCoupled_30Rnd",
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
            ],
            "SubZones": []
        }
    ]
}
```