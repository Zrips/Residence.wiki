# **Command List**  
Full Command List and explanation on command usage described below. [ ] brackets indicate an additional argument to provide. Do not include the brackets themselves.  To run a command as admin, use **/resadmin** instead of **/res**

## **General Commands**  
**/res ?** [_pagenumber_] - displays help. Typing a number at the end moves to a different page. Defaults to page 1.  
**/resadmin** - use this instead of /res whenever you want to run something as admin.  

## **Selection Commands**  
**/res select** [_x y z_] - select a cuboid area to protect, using either the selection tool (wooden axe by default) or specifying X, Y, and Z as a distance on those axes from the center point where you are standing.  
  Example: /res select 10 5 10 would select an area of 21 wide x 11 high x 21 long which is double the selection size plus the one block you are standing on.  
**/res select chunk** - Select a whole chunk for protection.  
**/res select expand** [_amount_] - Expand selection in direction your looking.  
**/res select size** - show selected area size.   
**/res select shift** [_amount_] - Shift selection in direction your looking.  
**/res select vert** - expand selection from sky to bedrock.  
**/res select worldedit** - use an area defined by WorldEdit.  

## **Creation Commands**  
• /res area [add/remove/replace] [areaID] - Add or remove areas to the residence. These can overlap with areas of the same residence.  
• /res create [ResidenceName] - create a residence. Use after you have selected the starting [x y z] and ending [x y z] points with the selection tool or /res select [x y z] command.  
• /res remove [ResidenceName] - remove a residence by name.  
• /res removeall - remove all your residences.  
• /res subzone [SubZoneName] - create a subzone in your residence. You must be the owner to do this.  

## **Info Commands**  
• /res area list [residence] - list areas within a residence.  
• /res area listall [residence] - list areas and their coordinates for a residence.  
• /res current - show residence you're currently in (since 2.3.3).  
• /res info  - get info on a residence, leave off to view info on the one your standing in.  
• /res list - list residences you own.  
• /res listall - list all residences.  
• /res limits - list all important limitations.  
• /res sublist - list all subzones in current residence (since 2.3.3).  
• /res version - list plugin version information.  

## **Flag Commands**  
Flags defaults are located in the flags.yml file which enables the usage of flags and set defaults for newly created residences.  The flag names cannot be changed or localized (different languages), only enable/disable the use of the flag.  
• /res gset [GroupName] [flag] [true/false/remove] - set flags on different groups.  
• /res lset [blacklist/ignorelist] [material] - add/remove a material from the residence's blacklist / ignorelist.  
• /res lset info - list the Residence's blacklist/ignorelist settings.  
• /res pset [PlayerName] [flag] [true/false/remove] - set flags on different players.  
• /res set [residence] [flagName] [true/false/remove] - set flags on residences.  When standing in a residence, the residence name is not required.  When the GUI option is enabled in the config.yml, using /res set with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.

## **Utility Commands**  
• /res expand [amount] - Expands existing residence you are standing in the direction you are facing by specified amount.  
• /res contract [amount] - Contracts existing residence you are standing in the direction you are facing by specified amount.  
• /res default [residence] - Restores residence to default flags.  
• /res give [residence] [player] - Gives residence to another player. Player must be online and you have to own the residence.  
• /res lists - Predefined residence permission lists, do '/res lists' for details.  
• /res message [residence] [enter/leave] [message] - sets a enter or leave area message. You can omit the [residence] argument if you are standing in it.  
• /res message [residence] remove [enter/leave] - removes a enter or leave message.  
• /res mirror [source] [target] - mirrors permissions from one residence to another. You must be owner of both to do this.
• /res rename [OldName] [NewName] - Rename a residence. For subzones, OldName must the full name (parent.subzone), while NewName is only the new name.  
• /res renamearea [residence] [OldName] [NewName] - Rename a physical area attached to a residence.  
• /res tp [residence] - teleport to a residence location. Use /res tpset first to set the tp location for players to go to.  
• /res tpset - set the exact teleport location in your residence including where you are facing.  
• /res unstuck - moves you outside the protected area your in when you are unable to move.  

## **Market / Economy Commands**  
• /res lease [renew/cost] [residence] - renew / show cost of renewing a residence. Cost only applies if using iConomy.  
• /res market list - view the list of residences for sale.  
• /res market info [residence] - view info on a residence for sale.  
• /res market sell [residence] [amount] - put up a residence for sale.  
• /res market unsell [residence] - stop selling a residence.  
• /res market buy [residence] - buy a residence previously added to the sell list.  
• /res market rentable [residence] [cost] [days] repeat:t/f - Make a residence rentable for [days] number of days at a time, at [cost] for that time period. If repeat:t, the residence will be rentable again automatically at the expire of the current renter.  
• /res market rent [residence] repeat:t/f - rent a residence, if repeat is true the residence will be re-rented upon expire automatically as long as the owner has repeat:t for the rentable.  
• /res market release [residence] - remove a residence from rent or rentable status.  

## **Admin Commands**  
• /resadmin lease set [residence] [#days/infinite] - sets a lease on a residence to expire in # days or to never expire.  
• /resadmin removeall [player] - remove all residences owned by a player.  
• /resadmin setowner [residence] [player] - change a residences owner to another player.  
• /resadmin server [residence] - set a Residence to server owned.  
• /resload - Loads the residence plugin. NOTE Any changes in res.yml will not be overwritten. Use this setting if you recently added/changed res.yml and want to push the changes to the server.  
• /resreload - Reloads the residence plugin. NOTE Will overwrite any changes in the res.yml to the settings originally loaded with the plugin/server. Do not use if you added/changed anything in res.yml. Use /resload instead.  
• /resworld remove [world] - Removes every residence in a world. NOTE: Be very careful with this! This will remove all residences saved in the specified world and CANNOT be undone.  
...  
...  
...  
more to come  

