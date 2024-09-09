# JBFS Commands
These commands are for the main plugin
## User commands
These commands are available to all players
### jhelp
```
Aliases:
 -sm_jhelp
Purpose:
 Open a help menu for JBFS related commands. Warden related commands are shown if you are currently Warden.
```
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
### surrender
```
Aliases:
 -sm_surrender
Purpose:
 Allows a prisoner to surrender their weapons, removing them and announcing to chat.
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
### wmute
```
Aliases:
 -sm_wmute
Purpose:
 Toggles a server wide mute. During this time, only the Warden's voice will be heard.
 If configured, Admins will be able to talk during this time as well.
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
# Gang Commands
These are commands specific to the Gang plugin, if installed.
## Regular user commands
### ganghelp
```
Aliases:
 -sm_ganghelp
 -sm_ghelp
Purpose:
 Prints a help message in chat for gang commands. Only shows commands player can use.
```
### gangmenu
```
Aliases:
 -sm_gangmenu
 -sm_gmenu
 -sm_gm
 -sm_g
Purpose:
 Opens the Gang menu. Easier usage of gang commands, plus access to gang shop.
```
### gangcreate
```
Aliases:
 -sm_gangcreate
Purpose:
 Creates a gang with the specified name. Gang names must be unique
 Uniqueness is determined by removing all special characters/numbers, and setting lowercase
Usage:
 sm_gangcreate <name of gang>
```
### gangjoin
```
Aliases:
 -sm_gangjoin
 -sm_gjoin
Purpose:
 Join the gang you have been most recently invited to.
```
## Gang Commands
These commands require being in a gang to use
### gangleave
```
Aliases:
 -sm_gangleave
 -sm_gleave
Purpose:
 Leave your gang.
 If Boss, you cannot leave if there are other members in your gang.
 If Boss and alone in gang, gang will be disbanded
```
### ganglist
```
Aliases:
 -sm_ganglist
 -sm_glist
Purpose:
 List ALL members of your gang, including those offline.
 Includes a member id for each, so offline users can be targeted by kicks/promotes.
```
### gangpoints
```
Aliases:
 -sm_gangpoints
 -sm_gpoints
Purpose:
 Prints in chat the number of points your gang has.
```
### gangchat
```
Aliases:
 -sm_gangchat
 -sm_gc
Purpose:
 Toggles Gang Chat.
 If enabled, all user chat messages are only send to other gang members.
 If disabled, messages are sent as normal.
```
## Officer commands
These commands require being of rank Officer in the gang to use
### ganginvite
```
Aliases:
 -sm_ganginvite
 -sm_ginvite
Purpose:
 Invite a player to your gang.
 Can only be used by Officers or above.
Usage:
 sm_ganginvite <#userid|name>
```
## Boss commands
These commands require being a gang boss to use
### gangname
```
Aliases:
 -sm_gangname
 -sm_gname
Purpose:
 Renames the gang. Requires a unique name to be selected
Usage:
 sm_gangname <new gang name>
```
### gangtag
```
Aliases:
 -sm_gangtag
 -sm_gtag
Purpose:
 Sets the Gang tag. Only relevant if server has gang tags enabled
 Limited to 4 characters
Usage:
 sm_gangtag <TaG>
```
### gangpromote
```
Aliases:
 -sm_gangpromote
 -sm_gpromote
Purpose:
 Promotes a member of your gang. Muscle to Officer, Officer to Boss.
 Boss promotions require an extra confirmation step.
 Requires the member ID of a gang member, obtained from sm_ganglist
Usage:
 sm_gangpromote <member_id>
```
### gangdemote
```
Aliases:
 -sm_gangdemote
 -sm_gdemote
Purpose:
 Demotes a member of your gang from Officer to Muscle.
 Requires the member ID of a gang member, obtained from sm_ganglist
Usage:
 sm_gangdemote <member_id>
```
### gangkick
```
Aliases:
 -sm_gangkick
 -sm_gkick
Purpose:
 Kicks a member from your gang.
 Requires the member ID of a gang member, obtained from sm_ganglist
```
## Admin Commands
### givepoints
```
Aliases:
 -sm_givepoints
Purpose:
 Give a player (and their gang) the specified number of gang points
Usage:
 sm_givepoints <#userid|name>
```
### gdp
```
Aliases:
 -sm_gdp
Purpose:
 Debug command, shows stored gang variables of a player
Usage:
 sm_gdp <#userid|name>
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
