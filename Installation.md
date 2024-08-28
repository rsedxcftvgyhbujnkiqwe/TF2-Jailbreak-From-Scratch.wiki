# Installation
## Using latest release:

### Installing the plugin
1. Head over to the [Releases](https://github.com/rsedxcftvgyhbujnkiqwe/TF2-Jailbreak-From-Scratch/releases) page and download the latest JBFS release.
2. Unzip the release file into your sourcemod folder.
3. Install the [requirements](#requirements)

### Requirements
#### TF2Utils
Plugin by nosoop, exposes many helpful functions that the main plugin needs to function.

Source: [https://github.com/nosoop/SM-TFUtils](https://github.com/nosoop/SM-TFUtils)
#### TF2Attributes
Plugin by FlaminSarge/nosoop, allows setting of attributes which the main plugin needs to function.

Source: [https://github.com/FlaminSarge/tf2attributes](https://github.com/FlaminSarge/tf2attributes)
#### VScript (optional, recommended)
Plugin by FortyTwoFortyTwo. If installed, this enables the vscript functionality of the main plugin. It creates some calls and functions that maps can access through vscript, in order to mesh better with the plugin and get information that before vscript would have been inaccessible

**The VScript plugin requires a dev version of sourcemod.** Specifically, `1.12.7054` or greater. Any recent stable version after that will work, however  `1.12.7054` appears to be stable and is what I would recommend to use before 1.12 is officially released.

Source: [https://github.com/FortyTwoFortyTwo/VScript](https://github.com/FortyTwoFortyTwo/VScript)
#### Sourcebans++ (optional)
If installed, the mic-checking functionality in the main plugin will include checking for sourcecomms mutes.

Source: [https://github.com/sbpp/sourcebans-pp](https://github.com/sbpp/sourcebans-pp)

## Gang plugin
Same process, except download the latest JBFS Gangs release.
### Requirements
#### Chat Processor
Plugin by drixevel, allows hooking and modifying chat. Required for gang chat and gang tags to function.

Source: [https://github.com/Drixevel-Archive/Chat-Processor](https://github.com/Drixevel-Archive/Chat-Processor)

## Timeout plugin
Same process, except download the latest JBFS Timeout release. There are no special requirements or dependencies for the timeout plugin, it will work as long as the main plugin is loaded.

# Updating
If you are updating an existing install, make sure you do not accidentally overwrite your configuration files, located in `addons/sourcemod/configs/jbfs/`. The releases come with some defaults, and will overwrite any existing files you have if you simply drag and drop the folder. Before dropping, remove any config files from your unzipped folder as to preserve your existing configs.