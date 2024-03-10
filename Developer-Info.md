Currently, I did not write this plugin with much integration in mind with other plugins, because I made it mostly for myself. Practically nothing within the plugin is exposed because there is no reason for it to be at the moment.

#### Howto
The include file `scripting/include/jbfs.inc` contains exposed natives and their definitions.

## Guard banning
There is a timeout plugin included in this repo. If you would like to make your own, you can look at it for examples on how a teamban plugin might be set up. It implements bans in a round-based way, rather than a per minute way. Currently there is no plan to add a minute based ban system for the timeout plugin, so if that is what you desire you can use the natives below to integrate.

### Natives
The way the guardban system works, is that there is a global bool array in the main plugin which stores whether each currently connected client is guardbanned. **The value is set to false if the player disconnects** so you do not need to handle removing it on player disconnect, otherwise it is completely untouched by the plugin and it is only read. When a player spawns, if they are guardbanned and they spawn as a blue, they are immediately moved to red. 

As you can see the natives are very barebones and only seek to expose the guardban array. All persistent storage, round checking, etc. will have to be done by the third party plugin. The timeout plugin gives an example of how you could use SQL to achieve this, with only the provided natives.

#### JBFS_AddGuardBan
Given a client index, set their guard ban status to true. Returns true if it was successfully set, returns false if client was already guardbanned.
#### JBFS_RemoveGuardBan
Given a client index, set their guard ban status to false. Returns true if it was successfully set, returns false if client was not guardbanned.
#### JBFS_AddGuardBan
Given a client index, return their guard ban status

## Misc Natives
Miscellaneous Natives available for integration

#### JBFS_GetLRWinner
Returns the client index of the current LR winner. Most reliable after round end, reset on next round.
#### JBFS_IsWarday
Returns true/false depending on if the current round is a warday. Updated on round start, not during setup.
#### JBFS_IsFreeday
Given a client index, returns whether they are considered a freeday. Updated during setup