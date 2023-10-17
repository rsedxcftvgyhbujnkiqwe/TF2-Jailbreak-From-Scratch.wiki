Currently, I did not write this plugin with much integration in mind with other plugins, because I made it mostly for myself. Practically nothing within the plugin is exposed because there is no reason for it to be at the moment.

## Guard banning
There is a currently unfinished timeout plugin (JailbreakFromScratch_Timeout.sp) which is meant to be a round-based guardban system. I got bored and stopped when I realized it would have to account for players disconnecting then reconnecting to circumvent a ban.

However, there are some useful natives so that if you'd like to create a teamban plugin to integrate with this, it will be at least somewhat possible.

### Natives
The way the guardban system works, is that there is a global bool array in the main plugin which stores whether each currently connected client is guardbanned. The value is set to false if the player disconnects, otherwise it is completely untouched by the plugin and it is only read. It is only used currently in the auto balance function, so that on round start all guardbanned players will be swapped to red. 

#### Howto
The include file `scripting/include/jbfs.inc` contains the natives. As you can see it is very barebones and only seeks to essentially expose the guardban array. All persistent storage, round checking, etc. will have to be done by the third party plugin.

#### JBFS_AddGuardBan
Given a client index, set their guard ban status to true. Returns true if it was successfully set, returns false if client was already guardbanned.
#### JBFS_RemoveGuardBan
Given a client index, set their guard ban status to false. Returns true if it was successfully set, returns false if client was not guardbanned.
#### JBFS_AddGuardBan
Given a client index, return their guard ban status
