# JBFS Commands
These commands are for the main plugin
## User commands
These commands are available to all players
### warden
```
Aliases: 
 -sm_w
 -sm_warden
Purpose:
 Become the Warden, if the warden is unlocked and not taken.
```
### friendlyfire
```
Aliases:
 -sm_ff
Purpose:
 Print the current state of friendly fire in chat
```
### fire
```
Aliases:
 -sm_fire
Purpose:
 Cast a vote to fire the current warden. Guards may cast vote depending on server config
```
### lastrequest
```
Aliases:
 -sm_lr
Purpose:
 Print the current LR in chat for all players
```
## Warden Commands
These are commands that become available upon becoming the warden
### unwarden
```
Aliases:
 -sm_uw
 -sm_unwarden
Purpose:
 Retire from warden, unlocking it for others
```
### opencells
```
Aliases:
 -sm_oc
 -sm_opencells
Purpose:
 Open the cell doors (if map configured)
```
### closecells
```
Aliases:
 -sm_cc
 -sm_closecells
Purpose:
 Close the cell doors (if map configured)
```
### wmenu
```
Aliases:
 -sm_wm
 -sm_wmenu
 -sm_wardenmenu
Purpose:
 Open the Warden menu, which contains a few frequently used commands as buttons
```
### wardenff
```
Aliases:
 -sm_wff
 -sm_wardenff
Purpose:
 Toggle Friendly-Fire
```
### wardencol
```
Aliases:
 -sm_wcc
 -sm_wcol
 -sm_wardencol
Purpose:
 Toggle Collisions
```
### marker
```
Aliases:
 -sm_marker
Purpose:
 Create a Marker where you are looking
```
### givelr
```
Aliases:
 -sm_glr
 -sm_givelr
Purpose:
 Open a menu to give a player Last Request
```
## Admin Commands
These are commands available to admins, based on server configuration
### awmenu
```
Aliases:
 -sm_awm
 -sm_awmenu
Purpose:
 Open the Admin warden menu, which contains all the admin jailbreak related commands. 
 Only those the admin has access to are displayed.
```
### forcewarden
```
Aliases:
 -sm_fw
 -sm_forcewarden
Purpose:
 Force a player to become warden. If none is specified, a random eligible player is selected
Usage:
 sm_forcewarden <#userid|name>
```
### forceunwarden
```
Aliases:
 -sm_fuw
 -sm_forceunwarden
 -sm_forceretire
Purpose:
 Forcibly remove the current warden
```
### lockwarden
```
Aliases:
 -sm_lw
 -sm_lockwarden
Purpose:
 Lock the warden role, so that guards cannot choose to become warden
```
### unlockwarden
```
Aliases:
 -sm_ulw
 -sm_unlockwarden
Purpose:
 Unlock the warden role, so that guards can choose to become warden
```
### jailtime
```
Aliases:
 -sm_jt
 -sm_jtime
 -sm_jailtime
Purpose:
 Set the remaining time in the round, in seconds
Usage:
 sm_jailtime <seconds>
```
### forceopencells
```
Aliases:
 -sm_foc
 -sm_forceopencells
Purpose:
 Open the cell doors (if map configured)
```
### forceclosecells
```
Aliases:
 -sm_fcc
 -sm_forceclosecells
Purpose:
 Close the cell doors (if map configured)
```
### adminff
```
Aliases:
 -sm_aff
 -sm_adminff
Purpose:
 Toggle Friendly-Fire
```
### admincol
```
Aliases:
 -sm_acc
 -sm_acol
 -sm_admincol
Purpose:
 Toggle Collisions
```
### forcelr
```
Aliases:
 -sm_flr
 -sm_forcelr
Purpose:
 Open a menu to give an eligible player a last request
```
### freeday
```
Aliases:
 -sm_freeday
Purpose:
 Give the targeted player a freeday (invulnerability, particles, etc.)
Usage:
 sm_freeday <#userid|name>
```
# Timeout Commands
These are commands specific to the timeout plugin, if installed.
## User commands
### timeoutstatus
```
Aliases:
 -sm_timeoutstatus
Purpose:
 Display in chat if you have a timeout. If so, displays number of rounds and reason.
```
## Admin commands
### timeout
```
Aliases:
 -sm_timeout
Purpose:
 Issue a timeout to the targeted user, optionally with a reason.
 They will be guard banned for the specified number of rounds.
Usage:
 sm_timeout <#userid|name> <rounds> <reason>
```
### untimeout
```
Aliases:
 -sm_untimeout
 -sm_rtimeout
Purpose:
 Remove a timeout on the targeted user.
Usage:
 sm_untimeout <#userid|name>
```
### timeoutstatus
```
Aliases:
 -sm_timeoutstatus
Purpose:
 Display timeout status for a specified user
Usage:
 -sm_timeoutstatus <#userid|name>
```