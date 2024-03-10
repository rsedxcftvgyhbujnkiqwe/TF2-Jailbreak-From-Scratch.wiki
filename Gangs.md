This page exists to enlighten the reader about mechanics of the gang plugin.

## Ranks
There are currently three ranks in a gang:

1. Muscle
2. Officer
3. Boss

### Muscle
The Muscle are the average gangoons in your gang. They have no special privileges and are the lowest rank. They are able to chat with other gang members, and receive any buffs that higher level members purchase. Anyone invited to the gang starts out as Muscle
### Officer
Officers are higher level gangoons, with the ability to invite players to the gang and purchase buffs in the gang shop. The Boss can choose to promote Muscle to Officers.
### Boss
The Boss is the owner of the gang. The Boss has executive command over the gang, and can invite, kick, promote, and demote as he pleases. The Boss can also change the name or tag of the gang at any point. By default, creating a gang places you as the Boss of that gang. You can step down as Boss by promoting a fellow Officer gang member.

## Gang Chat
Gang Chat is a feature, enabled by default, which allows gang members to communicate secretly with each other in text chat. Using the `sm_gangchat` command toggles it on.

Once on, any message sent will only be visible by other gang members. Using `sm_gangchat` again will toggle it off. 

## Points
Gang Points can be used to purchase items in the shop. Currently, there are two ways to acquire points:

1. Having gang members alive on the red team at the end of the round
2. The round ending, and a gang member having won last request

### Alive Points
Alive points are calculated as follows:
```(num_alive_red_gang_members - num_alive_blue_gang_members) * 50```

Points cannot be lost this way, so negative points are ignored (if more blues than reds)
### Last Request points
The gang will gain 500 points if a member won last request on round end, regardless if they are dead or alive.

## Shop
The gang shop has a few purchases. As of now, all gang purchases will go into effect the next time the round starts. They can be purchased at any point before that, including during the pre-round setup. Currently, in order to buy from the shop you need to either be an Officer or the Boss. The shop can be accessed from the gang menu.

### Buffs (2000 points)
There are three buffs, Minicrits, Healing, and Resist. They correspond to the soldier banners - Buff Banner, Concheror, and Battalion's Backup. When purchased, on next round start **all** gang members will receive the buff, including ones on the guard team. The buff will persist the entire round until the round ends, regardless of whatever else happens. (If a map were to remove one of these conditions, then it would be gone for the rest of the round. Be careful!)

### Teleport (1000 points)
The Gang Teleport shop item serves to allow gang members to congregate. On purchase, the purchaser becomes the warp target. When the round starts, all gang members on red are teleported to the warp target.

In the event the warp target is not found, such as them joining the guards, dying, leaving the server, etc., another member will be selected. Selection priority goes Boss -> Officer -> Muscle.