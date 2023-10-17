# Weapon Blocker (weapons.cfg)
The Weapon blocker is a built in functionality of the plugin that allows specific weapons to be conditionally prevented from use. Many of these weapons are ones that normally do not fit into the jailbreak gamemode, such as the PDA.
## Explanation
There are 3 sections within the weapon config file.
1. Ammo
2. Warday
3. All

Each of these sections will do different things to the weapons you define in them.

In order to define a weapon in a section, you must set a key (the exact key name is irrelevant. incrementing numbers are used for demonstration), and then a value such that the value is the [item definition index](https://wiki.alliedmods.net/Team_fortress_2_item_definition_indexes) for the specific item. Note that for some items with skins, all skins must be banned, not just the base item.

Note that the PDA(+destruction PDA + toolbox), as well as the disguise-kit, can have their functionality disabled through convars. Therefore, if you disable or throttle them with convars, you can remove those weapons from the weapon blocker if you would like to allow players to be able to pull out said weapons, even if they can't use them (allow spies to spycrab, for instance). Additionally for the PDA, even if you allow them to place buildings, prisoner ammo is removed on spawn and therefore prisoners will not be able to build until they pick up ammo.
### Ammo
Weapons defined in this section are only available if the player has ammo. This means prisoners will lose them by default, while guards will still spawn with them. In order for a prisoner to gain the weapons back, they must pick up an ammo kit.

Examples of common items for this category would be the Jarate, Bonk, and Flying Guillotine. These are items that would be quite an issue to have as a prisoner.

One important thing to note about weapons in this category, is that they are removed **before** ammo is removed from player weapons. Thus, if a weapon is placed in this category, the plugin will simply dereference it until ammo is picked up, rather than trying to drain the weapon's ammo. This is beneficial because certain weapons, such as the Cow Mangler/Pomson/Righteous Bison will break completely if the plugin removes their ammo. So, defining them in this section allows for prisoners to lose them upon spawn, and use them properly upon picking up ammo. Sandwiches could also be placed in this category, if you want to have the requirement for obtaining it be ammo kits instead of health kits.
### Warday
Weapons defined in this section are only available to the player if the current LR is classified as a warday.

Examples of common items for this category would be the PDA, Disguise-kit, and Thermal Thruster. The types of items that don't fit with regular jailbreak gameplay, even with ammo.

If the weapon is in this category, it is deleted and completely removed from the player rather than being dereferenced, and will not be re-added upon picking up ammo. If the `sm_jbfs_replaceweapon` ConVar is set, weapons removed from this category will be replaced by the stock equivalent for their slot.
### All
Weapons defined in this section are completely banned and players will not spawn with them under any circumstances.

If the weapon is in this category, it is deleted and completely removed from the player rather than being dereferenced, and will not be re-added upon picking up ammo. If the `sm_jbfs_replaceweapon` ConVar is set, weapons removed from this category will be replaced by the stock equivalent for their slot.
## Default configuration
```c++
"Weapons"
{
    "Ammo"
    {
        "0"     "46" //bonk
        "1"     "1145" //festive bonk
        "2"     "163" //crit-a-cola
        "3"     "222" //mad milk
        "4"     "1121" //mutated milk
        "5"     "812" //flying guillotine
        "6"     "833" //flying guillotine genuine

        "7"     "58" //jarate
        "8"     "1083" //festive jarate
        "9"     "1105" //bread jarate

        "10"     "441" //cow mangler
        "11"     "442" //righteous bison
        "12"    "588" //pomson
    }
    "Warday"
    {
        "0"     "1180" //Gas passer
        "1"     "1179" //Thermal thruster

        "2"     "25" //PDA
        "3"     "737" //Strange PDA
        "4"     "26" //Destruction PDA
        "5"     "28" //Toolbox

        "6"     "27" //disguise kit

        "7"     "30" //invis watch
        "8"     "212" //invis watch Strange
        "9"     "59" //dead ringer
        "10"    "60" //cloak and dagger
        "11"    "297" //enthusiast timepiece
        "12"    "947" //quackenbirdt
    }
    "All"
    {
    }
}
```
# Map config (map.cfg)
The map config file is a list of maps, and some values that can be tweaked for them.

Note that if the plugin does not find an entry for the current map, it will attempt to create one by parsing default values from the map, then saving them to the config file automatically. 

There are two main components of the map configuration:
1. Cells
2. LR Spawns

### Cells
The cells configuration is simply the targetname of the cell door entity. By default the plugin will attempt to look for an entity named `cell_door.` If it does not find it, or you wish to set another entity, simply write the targetname of the intended cell door entity.

### LR Spawns
The LR Spawn configurations is a list of coordinates for various LR situations.
1. LR_Freeday_Spawn will be used when a player is granted freeday (not freeday for all!)
2. LR_Red/Blue_Spawn will be used for LRs classified as wardays (potentially others in the future)

Within each section, there is a key `enabled`. If set to 1, the plugin will use whatever the coordinates are listed during the respective LR. If set to 0, the section will be ignored and players will not be teleported during that circumstance.

The plugin will automatically attempt to find spawns, which are defined by the map maker using logic_relays with names starting with `lrspawn_`. The configuration file takes precedent over the map defined spawns, as the map defined spawns are only read once upon map load and saved to config, if config is not present. 

## Sample map configuration
```c++
"maps"
{
        "jb_jbfs_plugin_test"
        {
                "Cells"         "cell_door"
                "LR_Freeday_Spawn"
                {
                        "CoordX"                "0.000000"
                        "CoordY"                "0.000000"
                        "CoordZ"                "24.000000"
                        "enabled"               "1"
                }
                "LR_Red_Spawn"
                {
                        "CoordX"                "0.000000"
                        "CoordY"                "384.000000"
                        "CoordZ"                "24.000000"
                        "enabled"               "1"
                }
                "LR_Blue_Spawn"
                {
                        "CoordX"                "0.000000"
                        "CoordY"                "-384.000000"
                        "CoordZ"                "24.000000"
                        "enabled"               "1"
                }
        }
}
```