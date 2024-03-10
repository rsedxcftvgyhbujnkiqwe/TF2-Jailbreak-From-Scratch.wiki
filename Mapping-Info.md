## Introduction
JBFS Features a lot of useful integrations between the map and the plugin. This page contains all you need to know as a mapper.

`logic_relay` is used many times for integration purposes, because it is an entity which can have an origin and an angle, but it does not consume any edicts (which are usually heavily used in jailbreak)

## Custom LRs
This plugin allows maps to have their own, map specific LRs.

1. Create a `logic_relay` with the targetname `jblr_My Custom LR`
2. Set up the outputs in the relay such that they "trigger" whatever your custom LR is
3. Your custom LR will show up in the LR menu as 'My Custom LR'

Unfortunately due to technical limitations, vscript (probably) can't be called directly. This is a good workaround. If your LR is vscript based, simple make the relay call a RunScriptCode in order to activate.

## Cell Doors
JBFS will look for a variety of cell door types.

By default, it will search for the entity `cell_door`, and whenever the doors are opened, it will attempt to call it.

Supported door types are: 
```
func_door
func_door_rotating
logic_relay
func_breakable
```
In the case of logic_relay, it will be sent the `Trigger` output on open **and** close. If your doors use a logic relay, I suggest working with a `logic_branch` and calling it from the relay in order to allow both opening and closing from the same relay.

In the case of func_breakable, when the doors are opened they will be issued the `Break` output, and nothing will happen on close. It may be easier to control this with a logic relay if you so choose.

Server owners may also override the name of the cell doors in the `jbfs/maps.cfg` config file, in the case that your map does not have the door named `cell_door`.

## LR Spawns
JBFS has a system to allow maps to set a default spawn for LR days.

There are 3 supported LR spawns:
1. Freeday Spawn (`logic_relay` named `lrspawn_freeday`)
2. Red Warday Spawn (`logic_relay` named `lrspawn_red`)
3. Blue Warday Spawn (`logic_relay` named `lrspawn_blue`)

On the respective days, qualifying players will be teleported to the origin of the named relay. More specifically, when the map is loaded, the coordinates of the relay are checked once and saved. They currently cannot be moved.

Server owners may also override the location of these spawns in the `jbfs/maps.cfg` config file, in the case that your map does not have one or any of the listed relays.

## VScript Integration

There are a few ways in which the plugin integrates with vscript.

First, if this plugin is loaded and vscript integration is enabled, the variable `jbplugin` will be present in the root table, and will be set to `JBFS`. This is so that your script can run logic conditionally only if the plugin is actually loaded, and not fail if a different jailbreak plugin is loaded.

### Exposed functions

#### GetWarden
The `GetWarden` function is set in the root table. When called, it returns the userid of the current warden, or 0 if there is no warden.

Signature: `int GetWarden()`

Syntax: `warden = GetWarden()`
#### TakenAmmo
The `TakenAmmo` function is set in the root table. When called, it indicates to the plugin that a user has taken ammo. This results in actions such as returning banned weapons, removing freeday, and enabling certain attributes like double jumping. If  the only thing desired is removing freeday, instead use `SetRebel`

Signature: `void TakenAmmo(int userid, bool return_weapons)`

If `return_weapons` is false, any banned weapon removed by the plugin that would normally be given back by picking up ammo, will NOT be given back. An example could be the Bonk!

#### SetRebel
The `SetRebel` function is set in the root table. When called, it indicates to the plugin that a user has rebelled. Currently, the only function this has is removing freeday. Notably, this does NOT consider a user has taken ammo, so any ammo benefits are not given.

Signature: `void SetRebel(int userid)`

If `return_weapons` is false, any weapon removed by the plugin that would normally be given back by picking up ammo, will NOT be given back.

#### IsFreeday
The `IsFreeday` function is set in the root table. When called, it returns whether the passed userid is a freeday.

Signature: `bool IsFreeday(int userid)`

Syntax: `is_freeday = IsFreeday(userid)`
### Game Events
There are a few events defined that you can hook off of by defining a function named `OnScriptEvent_<event_name>`

#### JB_OnWarday
Fired when an LR Warday is activated. 

Example:
```
//fired when a warday begins
function OnScriptEvent_JB_OnWarday()
{
}
```
#### JB_OnSetWarden
Fired when the Warden is set. Sends the userid of the new warden in a table as the parameter `warden`

Example:
```
//fired when a warden is set
function OnScriptEvent_JB_OnSetWarden(params)
{
    printl(params.warden)
}
```
#### JB_OnRemoveWarden
Fired when the Warden is removed. Sends the userid of the removed warden in a table as the parameter `warden`

Example:
```
//fired when a warden is removed
function OnScriptEvent_JB_OnRemoveWarden(params)
{
    printl(params.warden)
}
```
### Complete VScript example
```javascript
ClearGameEventCallbacks()
jbfs_loaded <- false;
function OnPostSpawn()
{
//jbplugin is a variable in the root table
//once you confirm it exists, it can be accessed
//either with 'jbplugin' or '::jbplugin'
//for JBFS, it will be set to the string "JBFS"
    if ("jbplugin" in getroottable())
    {
        //will print to console: Plugin JBFS loaded!
        printl("Plugin " + ::jbplugin + " loaded!");
        jbfs_loaded = true;
    }
}
function OnScriptEvent_JB_OnWarday()
{
//called on round start, if the current LR is a warday
//useful for logic such as closing or opening areas
//or removing excess entities
    printl("Warday started!");
}
function OnScriptEvent_JB_OnSetWarden(params)
{
//called whenever the warden is set
//params.warden will be equal to the userid of the player
//who has become the warden
    printl("Warden: " + params.warden);
}
function OnScriptEvent_JB_OnRemoveWarden(params)
{
//called whenever the warden is unset
//params.warden will be equal to the userid of the player
//who was removed from warden
//this will often be called with the userid of 0, simply ignore
//it in order to process properly
    if (params.warden > 0)
    {
        printl("Removed warden: " + params.warden);
    }
}
__CollectGameEventCallbacks(this)

function ExampleFunction()
{
//the function GetWarden() is exposed in the root table
//so it should be able to be called as long as the plugin is loaded.
    if (jbfs_loaded)
    {
        printl("Current Warden: " + GetWarden())
    }
}


```
## Extra info

1. When player ammo is removed, for the pomson/cow mangler/righteous bison the weapon does not have it's ammo removed, instead the weapon is simply dereferenced and removed from `m_hMyWeapons`. If you have any games which give ammo to players, keep this in mind and also dereference it later if said game removes ammo afterwards.
2. There are many parts of the plugin (config based) that function based on when a player acquires ammo. This is done by checking if a player touches an ammo box. It can enable things like weapons such at the jarate, or it could even enable a scout to double jump. If your map gives players ammo for a game, it would be advised to **not** do it by spawning ammo kits, but instead doing it through vscript.