# Helper Functions for init.c
There are helper function to help you provide custom loadouts or skins to players based on their Affinity, Level, Humanity, or Stats

## Get Player Skin
```javascript
m_HeroesAndBandits.getPlayerSkin(PlayerID)
```
This will return the players skin based on what is defined in the BambiSkins, HeroSkins, or BanditSkins in the config file


## Get Player Affinity
```javascript
m_HeroesAndBandits.GetPlayerAffinity(PlayerID)
```
This will return the players Affinity in a string usually bambi, hero, bandit but this can be configured by the server admins will return bambi(Default Level Affinity) if the player can't be found


## Get Player Humanity
```javascript
m_HeroesAndBandits.GetPlayerHumanity(PlayerID) 
```
This will return the players Humanity in a float value, it will return 0 if the player can't be found


## Get Player Level Name
```javascript
m_HeroesAndBandits.GetPlayerLevelName(PlayerID) 
```
Returns the Level Name in a string, if the player doesn't exist it will return the default level's name (usually Bambi) if the player can't be found


## Get Player Stat
```javascript
m_HeroesAndBandits.GetPlayerStat(PlayerID, ActionName) 
```
Returns INT of the player stats for the Action specified, if a player or the player's stat doesn't exist it returns 0


## Recalculate Player Stats
```javascript
m_HeroesAndBandits.updatePlayerTotals()
```
This will load and then recalculate all of the player's humanity based on the current action values. Since this will load all players into the local system, it is recommended to remove the code and restart the server once it finishes booting. To prevent any potential performance decreases especially on large population servers.