# Developer Helper Functions
These functions are to help developers (they will not work as they are shown below in the unit.c)

### New Player Action
```Javascript
GetHeroesAndBandits().NewPlayerAction(PlayerID, ActionName) 
```
Adds an action to the player, adding an action to the player will update the stat, update the player's humanity, action must exist in the config or it will consider the action to give 0 humanity

### Get Player Affinity
```Javascript
GetHeroesAndBandits().GetPlayerAffinity(PlayerID) 
```
This will return the players Affinity in a string Ussaly bambi, hero, bandit but this can be configured by the server admins will return bambi(Default Level Affinity) if the player can't be found

### Get Player Humanity

```Javascript
GetHeroesAndBandits().GetPlayerHumanity(PlayerID) 
```
This will return the players Humanity in a float value, it will return 0 if the player can't be found

### Get Player Level
```Javascript
GetHeroesAndBandits().GetPlayerLevel(PlayerID) 
```
Returns the habLevel object will return the default level if player can't be found

### Get Player Level Name
```Javascript
GetHeroesAndBandits().GetPlayerLevelName(PlayerID) 
```
Returns the HabLevel Name in a string it will the default level's name usally Bambi if the player can't be found

### Get Player Stat
```Javascript
GetHeroesAndBandits().GetPlayerStat(PlayerID, StatName) 
```
Returns INT of the player stat, if player or the player's stat doesn't exist it returns 0
