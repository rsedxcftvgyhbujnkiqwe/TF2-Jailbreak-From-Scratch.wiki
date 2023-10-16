## Introduction
JBFS Features a lot of useful integrations between the map and the plugin. This page contains all you need to know as a mapper.

## Custom LRs
This plugin allows maps to have their own, map specific LRs.

1: Create a `logic_relay` with the targetname `jblr_My Custom LR`
2: Set up the outputs in the relay such that they "trigger" whatever your custom LR is
3: Your custom LR will show up in the LR menu as 'My Custom LR'

Unfortunately due to technical limitations, vscript (probably) can't be called directly. This is a good workaround. If your LR is vscript based, simple make the relay call a RunScriptCode in order to activate.
