# Gamemode ConVars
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
sm_jbfs_micbalance

Whether to check for guard microphones when autobalancing.
Plugin automatically logs players who use voice chat to acquire this.
If sourcebans++ is included, sourcecomms mute status will also be checked (muted = no mic)
0 = No
1 = Yes

Default = 1
```