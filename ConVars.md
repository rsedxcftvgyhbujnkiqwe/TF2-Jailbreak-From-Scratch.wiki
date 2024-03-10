# JBFS ConVars
ConVars for the main plugin
## Gamemode ConVars
ConVars related to the gamemode. Can be found inside of tf/cfg/sourcemod/JBFS.cfg
### BalanceRatio
```
sm_jbfs_balanceratio

Default balance ratio of blues to reds (num blues divided by num reds)

Default = 0.5 (1:2 blue:red ratio)
Min = 0.1
Max = 1.0
```
### TextChannel
```
sm_jbfs_textchannel

Default text channel for JBFS Hud text.
Hud text includes things such as the round timer.

Default = 4
Min = 0
Max = 5
```
### GuardCrits
```
sm_jbfs_guardcrits

Should guards have crits? (Minicrits not supported)
0 = No
1 = Yes

Default = 1
```
### RoundTime
```
sm_jbfs_roundtime

Number of seconds per round

Default = 600
Min = 120
```
### WardayTime
```
sm_jbfs_wardaytime

Number of seconds per round on a Warday

Default = 300
Min = 120
```
### FreedayTime
```
sm_jbfs_freedaytime

Number of seconds per round on a Freeday for all

Default = 300
Min = 120
```
### MicBalance
```
sm_jbfs_micbalance

Whether to check for guard microphones when autobalancing.
Plugin automatically logs players who use voice chat to acquire this.
If sourcebans++ is included, sourcecomms mute status will also be checked (muted = no mic)
Guards without a microphone are autobalanced before guards with a microphone.
0 = No
1 = Yes

Default = 1
```
### MicWarden
```
sm_jbfs_micwarden

Whether to check for microphone when assigning warden.
If yes, guards with no mic will not be randomly assigned warden,
and they cannot choose to become warden.
0 = No
1 = Yes

Default = 1
```
### FireVote
```
sm_jbfs_firevote

Enable the firing system, allowing players to fire the warden by popular vote.
0 = No
1 = Yes

Default = 1
```
### GuardFire
```
sm_jbfs_guardfire

If sm_jbfs_firevote = 1, allow guards (non-warden) to participate in the fire vote.
0 = No
1 = Yes

Default = 1
```
### FireRatio
```
sm_jbfs_fireratio

Ratio of eligible players required to fire the Warden.
If guard firing is enabled, guards count towards the eligible player count

Default = 0.7
Min = 0.1
Max = 1.0
```
### MarkerTime
```
sm_jbfs_markertime

Time in seconds before markers disappear.
If 0, markers are disabled.

Default = 10.0
Min = 0.0
Max = 20.0
```
### MarkerRadius
```
sm_jbfs_markerradius

Radius, in hammer units, of the warden marker.

Default = 256
Min = 32
Max = 512
```
### MarkerColor
```
sm_jbfs_markercolor

Hex color code to use for the warden marker

Default = FFFFFF (White)
```
### RemoveItem1
```
sm_jbfs_removeitemone

Remove anything in the item1 slot of all players.
Note: This does not remove spellbooks/canteens.
This does not actually seem to do much,
therefore this value should be left as 1 unless there is an explicit reason
0 = No
1 = Yes

Default = 1
```
### RemoveItem2
```
sm_jbfs_removeitemtwo

Remove anything in the item2 slot of all players.
Note: This does not remove spellbooks/canteens.
This does not actually seem to do much,
therefore this value should be left as 1 unless there is an explicit reason
0 = No
1 = Yes

Default = 1
```
### ReplaceWeapon
```
sm_jbfs_replaceweapon

If a weapon is blocked (in the Warday/All sections of the weapons.cfg file),
replace the weapon with the stock weapon for that slot.
0 = No
1 = Yes

Default = 1
```
### RedBuild
```
sm_jbfs_redbuild

Which buildings can red engineers build on regular days,
given that they have a PDA (removed from weapons.cfg) and they have ammo.

This config is a bit counter. If unfamiliar, 
simply add the number for each desired building together and set it to that.
0 = None
1 = Dispenser
2 = Teleporter
4 = Sentry

For example:
3 = Dispensers & Teleporters
5 = Dispensers & Sentries
7 = All 3 buildings

Default = 2
Min = 0
Max = 7
```
### BlueBuild
```
sm_jbfs_bluebuild

Which buildings can blue engineers build on regular days,
given that they have a PDA (removed from weapons.cfg) and they have ammo.

This config is a bit counter. If unfamiliar,
simply add the number for each desired building together and set it to that.
0 = None
1 = Dispenser
2 = Teleporter
4 = Sentry

For example:
3 = Dispensers & Teleporters
5 = Dispensers & Sentries
7 = All 3 buildings

Default = 2
Min = 0
Max = 7
```
### RedBuildWarday
```
sm_jbfs_wardaybuildred

If, on warday, and PDA is available, red engineers can build ALL buildings.
0 = No
1 = Yes

Default = 1
```
### BlueBuildWarday
```
sm_jbfs_wardaybuildbuild

If, on warday, and PDA is available, blue engineers can build ALL buildings.
0 = No
1 = Yes

Default = 1
```
### KillDroppedWeapon
```
sm_jbfs_killdroppedweapons

Kill dropped weapons?
Prevents reds from picking up a guard's weapon that contains ammo
0 = No
1 = Yes

Default = 1
```
### KillDroppedAmmo
```
sm_jbfs_killdroppedammo

Kill dropped ammo packs?
Prevents reds from picking up ammo kits from slain guards
0 = No
1 = Yes

Default = 1
```
### KillPointServerCMD
```
sm_jbfs_killpointservercmd

Kill the point_servercommand entity?
This entity allows maps to issue server commands.
0 = No
1 = Yes

Default = 1
```
### AirblastImmunity
```
sm_jbfs_airblastimmunity

Should players have immunity to the push force of airblasts?
0 = No
1 = Yes
Default = 1
```
### DoubleJump
```
sm_jbfs_doublejump

Can scouts double-jump?
0 = No (applies to all)
1 = With ammo (blues can by default, reds can upon picking up ammo)
2 = Yes (applies to all)

Default = 1
```
### DemoCharge
```
sm_jbfs_democharge

Can demomen charge with the shield?
0 = No (applies to all)
1 = With ammo (blues can by default, reds can upon picking up ammo)
2 = Yes (applies to all)

Default = 1
```
### Disguising
```
sm_jbfs_disguising

Can spies, with disguise kits, disguise?
0 = No (applies to all)
1 = With ammo (blues can by default, reds can upon picking up ammo)
2 = Yes (applies to all)

Default = 1
```
### LRSetTime
```
sm_jbfs_lrtime

Round timer will be set to this many seconds when LR is given to a prisoner
0 disables the time setting.

Default = 0
Min = 0
Max = 300
```
### AllowSurrender
```
sm_jbfs_allowsurrender

Allow prisoners access to the sm_surrender command, which removes their weapons and announces it to chat.
0 = No
1 = Yes

Default = 1
```
### AimNames
```
sm_jbfs_aimnames

Control Guard's ability to see Prisoner names by looking at them.
0 = No names
1 = Only warden sees names
2 = All guards see names

Default = 1
```
### AimTime
```
sm_jbfs_aimtime

How long a guard must be looking at a player to see their name
Only relevant if AimNames enabled

Default = 0.25
Min = 0.0 (instant)
Max = 5.0
```
### AimDistance
```
sm_jbfs_aimdistance

How far away guards can see prisoner's names
Only relevant if AimNames enabled

Default = 1024.0
Min = 128.0
Max = 16384.0
```
### WeaponSearch
```
sm_jbfs_weaponsearch

Allow guards to search prisoners for weapons by holding reload
0 = No
1 = Yes

Default = 1
```
### WeaponSearchTime
```
sm_jbfs_weaponsearchtime

Time required to search for weapons

Default = 3.0
Min = 0.5
Max = 5.0
```
### WardenLockTime
```
sm_jbfs_wardenlocktime

If warden is locked naturally, clamp the round time to this value (in seconds)
0 = System disabled

Default = 0
Min = 0
Max = 300
```
## Warden ConVars
ConVars that determine what commands the Warden is able to do. If the command is disabled here, it will not appear in the warden menu. These do NOT disable their admin command equivalents.
### WardenCells
```
sm_jbfs_wcmd_cells

Allow the warden to open/close the cell doors
0 = No
1 = Yes

Default = 1
```
### WardenFriendlyFire
```
sm_jbfs_wcmd_ff

Allow the warden to toggle friendly fire
0 = No
1 = Yes

Default = 1
```
### WardenCollisions
```
sm_jbfs_wcmd_ff

Allow the warden to toggle collisions
0 = No
1 = Yes

Default = 1
```
### WardenMarker
```
sm_jbfs_wcmd_marker

Allow the warden to create markers.
If no, markers are disabled.
0 = No
1 = Yes

Default = 1
```
## Admin ConVars
These ConVars are all bit counters for permissioning with the admin commands. If an admin command is forbidden for an admin, it will not show up in the admin warden menu.

See [https://wiki.alliedmods.net/Checking_Admin_Flags_(SourceMod_Scripting)](https://wiki.alliedmods.net/Checking_Admin_Flags_(SourceMod_Scripting)) for the list of admin flag bits.

### AdminWardenMenu
```
sm_jbfs_acmd_adminmenu

Admin flags required to access the admin warden menu

Default = 2
Min = 0
Max = 2097151
```
### ForceWarden
```
sm_jbfs_acmd_forcewarden

Admin flags required to force warden

Default = 2
Min = 0
Max = 2097151
```
### LockWarden
```
sm_jbfs_acmd_lockwarden

Admin flags required to lock/unlock warden

Default = 2
Min = 0
Max = 2097151
```
### JailTime
```
sm_jbfs_acmd_jailtime

Admin flags required to change jail round time
Default = 2
Min = 0
Max = 2097151
```
### Cells
```
sm_jbfs_acmd_cells

Admin flags required to open/close cells

Default = 2
Min = 0
Max = 2097151
```
### FriendlyFire
```
sm_jbfs_acmd_ff

Admin flags required to toggle friendly fire

Default = 2
Min = 0
Max = 2097151
```
### Collisions
```
sm_jbfs_acmd_cc

Admin flags required to toggle collisions

Default = 2
Min = 0
Max = 2097151
```
### ForceLR
```
sm_jbfs_acmd_forcelr

Admin flags required to forcibly give last request

Default = 2
Min = 0
Max = 2097151
```
### ForceFreeday
```
sm_jbfs_acmd_forcefreeday

Admin flags required to forcibly give a player freeday

Default = 2
Min = 0
Max = 2097151
```
# JBFS Gangs
These ConVars are specific to the Gangs plugin, if installed
### DatabaseName
```
sm_jbfsg_database

Name of the database config to use for storing gang data.
Configured in databases.cfg

Default = jbfsgangs
```
### AnnounceGangCreate
```
sm_jbfsg_announcegangcreate

Whether to announce to chat when a player creates a gang
0 = No
1 = Yes

Default = 1
```
### AnnounceGangName
```
sm_jbfsg_announcegangname

Whether to announce to chat when a gang changes their name
0 = No
1 = Yes

Default = 1
```
### GangChat
```
sm_jbfsg_gangchat

Enables the Gang Chat feature
0 = No
1 = Yes

Default = 1
```
### GangMaxSize
```
sm_jbfsg_maxgangsize

Maximum number of players allowed in a gang
Reducing this number will not kick excess members

Default = 12
Min = 1
Max = 64
```
### GangTags
```
sm_jbfsg_gangtags

Enable Gang Tags. Gangs set tags, and they appear in chat in front of names
0 = No
1 = Yes

Default = 1
```
# JBFS Timeout
These ConVars are specific to the Timeout plugin, if installed
## General
### DatabaseName
```
sm_jbfst_database

Name of the database config to use for storing timeouts.
Configured in databases.cfg.

Default = jbfstimeout
```
## Admin Commands
### Timeout
```
sm_jbfst_timeout

Admin flags required to issue timeouts on players.

Default = 2
Min = 0
Max = 2097151
```