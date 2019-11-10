# Town Roles Overview
Throughout your town, you are allowed to add or remove players to town roles. To add or remove players to roles, use the command `/t rank add/remove (playername)`. There are a total of three town roles excluding the mayor: Assistant, Helper and VIP.

To change the mayor, use the command `/t set mayor (playername)`(you can not get mayor back unless given by new mayor).

**PLEASE NOTE:** Only town mayors can add/remove players from ranks


## Rank Permissions
### Mayor:
* `towny.tax_exempt` - This exempts the player from paying taxes.
* `towny.command.towny.top` - This allows the player to see the top towns.
* `towny.command.town.*` - This allows the player to do everything related to the town.
* `towny.command.plot.*` - This allows the player to do everything related to plots in the town.
* `towny.claimed.owntown.*` - This allows the player to build, destroy, switch and use items in the town without limitations in permissions.
* `towny.command.nation.new` - This allows the player to create a new nation.
* `towny.command.nation.leave` - This allows the player to leave a nation.
* `towny.outlaw.jailer` - This allows the player to jail an outlaw.

### Assistant: 
* `towny.tax_exempt` - This allows the player not to pay taxes.
* `towny.command.town.claim.*` - This allows the player to do everything related to claims in the town.
* `towny.command.town.invite.add` - This allows the player to invite other players into towns.
* `towny.command.plot.*` - This allows the player to do everything related to plots in the town.
* `towny.command.town.toggle.public` - This allows the player to toggle the town's public status on/off.
* `towny.command.town.rank.vip` - This allows the player to grant vip rank to town residents.
* `towny.command.town.rank.helper` - This allows the player to grant helper rank to town residents.
* `towny.command.town.withdraw` - This allows the player to withdraw gold from the town bank.
* `towny.outlaw.jailer` - This allows the player to jail someone.
* `towny.claimed.owntown.*` - This allows the player to build, destroy, switch and use items in the town without limitations in permissions.

### Helper
The Helper town role has the following permissions:
* `towny.claimed.townowned.switch.*` - This allows the player to use any chests in claimed plots.

### VIP 
The VIP town role has the following permissions:
* `towny.cheat.bypass` - This allows the player to fly & etc inside the town regions.

### Default:
* `towny.command.resident.*` - This allows the player to do all resident commands.
* `towny.command.plot.claim` - This allows the player to claim a town plot.
* `towny.command.plot.unclaim` - This allows the player to unclaim a town plot.
* `towny.command.plot.forsale` - This allows the player to set a plot for sale.
* `towny.command.plot.notforsale` - This allows the player to set a plot not for sale.
* `towny.command.plot.toggle.*` - This allows the player to toggle pvp, fire spread and mob spawning in their plot.
* `towny.command.plot.set.perm` - This allows the player to toggle building, destroying, switching and item use in their plot.
* `towny.command.plot.set.reset` - This allows the player to reset their plot back to the default plot.
* `towny.command.town.online` - This allows the player to see who is online in their town.
* `towny.command.town.leave` - This allows the player to leave the town.
* `towny.command.town.deposit` - This allows the player to deposit gold into the town.
* `towny.town.spawn.town` - This allows the player to go to their town spawn.
* `towny.town.spawn.ally` - This allows the player to go to the town spawn of the nation's allies & other towns in the nation.
* `towny.chat.town` - This allows the player to talk in town chat.

## Mayor Titles
Depending on the amount of players a town has, a mayor gets a different title and a town gets a claim bonus, these titles go as follows:
* **Hermit** (1 player in town) & **0** town bonus & **Settlement** town title.
* **Chief** (2-4 players in town) & **16** town bonus & **Hamlet** town title.
* **Baron Von** (5-9 players in town) & **64** town bonus & **Village** town title.
* **Viscount** (10-19 players in town) & **124** town bonus & **Town** town title.
* **Count Von** (20-29 players in town) & **164** town bonus & **Large Town** town title.
* **Earl** (30-39 players in town) & **204** town bonus & **City** town title.
* **Duke** (40-49 players in town) & **254** town bonus & **Large City** town title.
* **Lord** (50-99 players in town) & **304** town bonus & **Metropolis** town title.
* **Megaman** (100+ players in town) & **404** town bonus & **Holycrapolis** town title.

Note: Towns start off with 16 claims and these starting claims are not counted towards the town or nation bonus.
