# **Command List**  
Full Command List and explanation on command usage described below. [ ] brackets indicate an additional argument to provide. Do not include the brackets themselves.  To run a command as admin, use **/resadmin** instead of **/res**

## **General Commands**  
**/res ?** [_pagenumber_] - displays help. Typing a number at the end moves to a different page. Defaults to page 1.  
**/resadmin** - use this instead of /res whenever you want to run something as admin.  

## **Selection Commands**  
**/res select** [_x y z_] - select a cuboid area to protect, using either the selection tool (wooden axe by default) or specifying X, Y, and Z as a distance on those axes from the center point where you are standing. Example: **/res select 10 5 10** would select an area of 21 wide x 11 high x 21 long which is double the selection size plus the one block you are standing on.  
**/res select chunk** - Select a whole chunk for protection.  
**/res select expand** [_amount_] - Expand selection in direction your looking.  
**/res select size** - show selected area size.   
**/res select shift** [_amount_] - Shift selection in direction your looking.  
**/res select vert** - expand selection from sky to bedrock.  
**/res select worldedit** - use an area defined by WorldEdit.  

## **Creation Commands**  
**/res area** [_add_/_remove_/_replace_] [_areaID_] - Add or remove areas to the residence. These can overlap with areas of the same residence.  
**/res auto** [_ResidenceName_] [_radius_] - Creates a residence using the maximum allowable settings from the groups.yml file for MaxEastWest, MaxNorthSouth, MaxUpDown and MaxHeight values as the size of the residence.
**/res create** [_ResidenceName_] - create a residence. Use after you have selected the starting [x y z] and ending [x y z] points with the selection tool or /res select [x y z] command.  
**/res remove** [_ResidenceName_] - remove a residence by name.  
**/res removeall** - remove all your residences.  
**/res setmain** [_ResidenceName_] - sets the residence to be the prefix of your chat indicating your main residence.  Note: confirmation messages states "Chainged main residence to xxx"  Correct spelling is "Changed".  Also, no changes in chat window so the "prefixing" isn't working unless I'm missing something?  
**/res subzone** [_SubZoneName_] - create a subzone in your residence. You must be the owner to do this.  

## **Info Commands**  
**/res area list** [_residence_] - list areas within a residence.  
**/res area listall** [_residence_] - list areas and their coordinates for a residence.  
**/res current** - show residence you're currently in (since 2.3.3).  
**/res info**  - get info on a residence, leave off to view info on the one your standing in.  
**/res list** - list residences you own.  
**/res listall** - list all residences.  
**/res limits** - list all important limitations.  
**/res sublist** - list all subzones in current residence (since 2.3.3).  
**/res tool** - this provides the player with what the selection tool is to use for the plugin when marking the primary and secondary positions.  Two lines will be returned:  
**- Selection Tool:** WOOD_HOE (or some other tool)  
**- Info Tool:** STRING  This doesn't add any value to a player, if anything perhaps change it to Block ID: #0290. The # associated with the tool itself.  
**/res version** - list plugin version information.  

## **Flag Commands**  
Flags defaults are located in the flags.yml file which enables the usage of flags and set defaults for newly created residences.  The flag names cannot be changed or localized (different languages), only enable/disable the use of the flag.  This section is not the same as /res lists commands.  Actions taken using commands below are executed immediately.  
**/res check** [_ResidenceName_] [_FlagName_] [_PlayerName_] - checks the residence for a flag on the residence or a player flag in the residence. If you wanted to know if "tp" was allowed, you could use **/res check MyResidence tp** and if it were set, you would get a confirmation like "Flag _tp_ applies to player zrips for residence MyResidence, value = True  
**/res clearflags [_ResidenceName_] - removes all currently set flags in a residence.  
**/res flags** - this provides the player with a list of flags which can be set on a residence or player.  
**/res gset** [_GroupName_] [_FlagName_] [_true_/_false_/_remove_] - set flags on different groups.  
**/res lset** [_blacklist_/_ignorelist_] [_material_] - add/remove a material (block) from the residence's blacklist / ignorelist.  
**/res lset info** - list the Residence's blacklist/ignorelist settings.  
**/res pdel** [_ResidenceName_] [_PlayerName_] - removes/deletes a player and its flags from the residence.  It does not kick a player if they are still in the residence when the command is used.  
**/res pset** [_PlayerName_] [_FlagName_] [_true_/_false_/_remove_] - set flags on different players.  
**/res reset** [_ResidenceName_] - resets all the flags on a residence to their defaults.  Very useful when trying to get something to work and want to start from scratch.  
**/res set** [_residence_] [_FlagName_] [_true_/_false_/_remove_] - set flags on residences.  When standing in a residence, the residence name is not required.  When the GUI option is enabled in the config.yml, using /res set with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.

## **Predefined Flag List Permission Commands**  
The commands in this section define a list to be used when residences are created.  A residence [_ListName_] with either [_PlayerName_] or [_GroupName_] are applied to a Residence when the **/res lists apply** command is executed.
**/res lists** - the command by itself without the arguments displays a lit of options to choose from which allows changes to predefined list of Flag Permissions for a Residence, Player or Group.  
**/res lists add** [_ListName_] - create a flag permissions list.  
**/res lists remove** [_ListName_] - remove a flag permissions list.  
**/res lists apply** [_ListName_] [_ResidenceName_] - apply the flag list to an existing residence. This will overwrite flag settings of the same name with those of the list specified.  
**/res lists set** [_ListName_] [_FlagName_] [_true_/_false_/_remove_] - enable / disable or remove a flag in a flags list.   
**/res lists pset** [_ListName_] [_PlayerName_] [_FlagName_] [_true_/_false_/_remove_] - enable / disable or remove a players flag in a flags list.  
**/res lists gset** [_ListName_] [_GroupName_] [_FlagName_] [_true_/_false_/_remove_] - enable / disable or remove a groups flag in a flags list.  (HOVER OVER EVENT is incorrectly showing help for **/res lists view**)    
**/res lists view** [_ListName_] - view all flag permissions of a flag list.  

## **Utility Commands**  
**/res command** [_ResidenceName_] [_allow/block/list_] - another level of security to either allow or block the use of commands being used in a residence. Using the **/res command list** will show all commands allowed or blocked for the residence.  Seems that using **/res command list** is what needs to be typed to get the list.  That doesn't follow the parameters above or enable players to check commands on another residence without actually being there.  There is also no remove option which would be needed and validation shouldn't allow and block the same command (it currently does).  Having an option to see what commands are being validate against would be a bonus.  
**/res compass** [_ResidenceName_] - sets the compass to point to the residence.  If you are holding the compass, it will direct you back to your residence?  Or is this doing something completely different?  
**/res current** - tells you which residence you are standing in.  Similar to the **/res info**, but this only displays "You are standing in Residence MyResidenceName".  
**/res confirm** - this is used where some actions require a confirmation/approval to continue.  Very similar to if you delete a file in a computer, it will prompt you to confirm you want to delete it as the action cannot be reversed.  
**/res expand** [_amount_] - Expands existing residence you are standing in the direction you are facing by specified amount.  
**/res contract** [_amount_] - Contracts existing residence you are standing in the direction you are facing by specified amount.  
**/res default** [_residence_] - Restores residence to default flags.  
**/res gui** - this is similar to pressing escape on some keyboards to close the chat window showing the commands you may have entered previously.  Not all operating systems recognize pressing an Esc button on a keyboard.  This command helps in this scenario.  
**/res give** [_residence_] [_player_] - Gives residence to another player. Player must be online and you have to own the residence.  
**/res material** [_Material_] - this doesn't appear to do anything but return "Invalid Material...".  If there is a specific type of material this works for, we need to provide a list to show it, or explain better what this is used for and why.  
**/res message** [_residence_] [_enter_/_leave_] [_message_] - sets a enter or leave area message. You can omit the [_residence_] argument if you are standing in it.  
**/res message** [_residence_] **remove** [_enter_/_leave_] - removes a enter or leave message.  
**/res mirror** [_source_] [_target_] - mirrors permissions from one residence to another. You must be owner of both to do this.
**/res rename** [_OldName_] [_NewName_] - Rename a residence. For subzones, OldName must the full name (parent.subzone), while NewName is only the new name.  
**/res renamearea** [_residence_] [_OldName_] [_NewName_] - Rename a physical area attached to a residence.  
**/res show [_ResidenceName_] - will show a visual effect outlining the residence provided.  If standing in the residence, the _ResidenceName_ is not required.  
**/res signconvert** - this will attempt to convert the saved sign data from 3rd party plugins.  I'm not sure what the usage is here or an example of when/why someone needs to use this command.  
**/res tp** [_residence_] - teleport to a residence location. Use **/res tpset** first to set the tp location for players to go to.  
**/res tpconfirm** - teleports the player to a residence when teleportation is not safe to do so.  
**/res tpset** - set the exact teleport location in your residence including where you are facing.  
**/res unstuck** - moves you outside the protected area your in when you are unable to move.  
  
  
## **Chat Commands**  
Chat channels are private chat sessions that only those who join "that channel" can see/reply to messages in them.  All users not in the chat channel will not be part of the conversations.  
**/res rc** [_ResidenceName_] - Joins current or defined residence chat channel **(note spelling in help is shown incorrectly as chanel) and the hover event shows description for rt, not rc**  The ResidenceName must match a Residence in the world in order to join the chat channel.  
**/res rc leave** - Leaves the current residence chat channel.  
**/res rc setcolor** [_ColorCode_] - Sets residence chat channel text color.  
**/res rc setprefix** [_NewName_] - Sets residence chat channel prefix.  
**/res rc kick** [_PlayerName_] - Kicks a player from the channel.  
**/res rc delprefix** [_NewName_] - this isn't listed, but shouldn't there be an option to remove the prefix if one is added.  
  

## **Market / Economy Commands**  
**/res lease** [_renew_/_cost_] [_residence_] - renew / show cost of renewing a residence. Cost only applies if using iConomy.  
**/res market list** - view the list of residences for sale.  
**/res market info** [_residence_] - view info on a residence for sale.  
**/res market sell** [_residence_] [_amount_] - put up a residence for sale.  
**/res market unsell** [_residence_] - stop selling a residence.  
**/res market buy** [_residence_] - buy a residence previously added to the sell list.  
**/res market rentable** [_residence_] [_cost_] [_days_] **repeat:** [_t_/_f_] - Make a residence rentable for [days] number of days at a time, at [_cost_] for that time period. If **repeat:t**, the residence will be rentable again automatically at the expire of the current renter.  
**/res market rent** [_residence_] **repeat:**[_t_/_f_] - rent a residence, if repeat is true the residence will be re-rented upon expire automatically as long as the owner has **repeat:t** for the rentable.  
**/res market release** [_residence_] - remove a residence from rent or rentable status.  
  
  
## **Shop Commands**
**/res shop** - displays the list of Shop commands used to create, like and vote on shops.  This provides a listing of "approved" shopping areas within the world making them more visible than just a sign.  
**/res shop list** - view a list of approved shops in the world.  
**/res shop createboard** [_Place_]w- creates a Shop Board where all shops can be listed.  
**/res shop vote** [_ResidenceName_] [_Amount_] - allows players to vote 1-10 on the popularity or approval rating of the shop.  
**/res shop like** [_ResidenceName_] - allows players to "like" a shop.  Similar to liking a post on a social site.  
**/res shop votes** [_ResidenceName_] [_PageNumber_] - displays all the votes for a residence with paging available if more than one page exists.  
**/res shop likes** [_ResidenceName_] [_PageNumber_] - displays all the likes for a residence with paging available if more than one page exists.  
**/res shop setdesc** [_Text_] - sets a text message/description for a Shop.  Color code is supported and multi-lines (use /n for a new line).  
  
  
## **Residence Bank Commands**
**/res bank** [_deposit/withdrawal_] [_ResidenceName_] [_Amount_] - deposits or withdraws money of a Residence Bank.  The residence must have the **bank** flag set to true.  
**/res resbank** [_deposit/withdrawal_] [_Amount_]  - deposits or withdraws money of a Residence Bank.  The residence must have the **bank** flag set to true and you must be standing in the residence.  
  
  
## **Admin Commands**  
**/resadmin lease set** [_residence_] [_#days_/_infinite_] - sets a lease on a residence to expire in # days or to never expire.  
**/resadmin removeall** [_player_] - remove all residences owned by a player.  
**/resadmin setowner** [_residence_] [_player_] - change a residences owner to another player.  
**/resadmin server** [_residence_] - set a Residence to server owned.  
**/resadmin signupdate** - this command updates signs (sign update), not (signup date).  However, when I tried this even selecting some signs, all I get returned is "0 signs updated!".  So we'll need an example scenario of when/how to use this.  
**/resload** - Loads the residence plugin. NOTE Any changes in res.yml will not be overwritten. Use this setting if you recently added/changed res.yml and want to push the changes to the server.  
**/resreload** - Reloads the residence plugin. NOTE Will overwrite any changes in the res.yml to the settings originally loaded with the plugin/server. Do not use if you added/changed anything in res.yml. Use **/resload** instead.  
**/resworld remove** [_world_] - Removes every residence in a world. NOTE: Be very careful with this as it will remove all residences saved in the specified world and CANNOT be undone.  

## **Console Commands**
**res listall -a** - Provides a complete listing of all residences without pagination. Note: If your world has thousands of residences, it could cause slight lag until the list completes.  
**res listall** - provides a complete listing of all residences with pagination.  In game, there will be six (6) residences per page and in console, there will be twenty (20) residences per page.  Each will show Page # of ### at the top of each page.  
**res removeworld [_WorldName_] - removes the world from the server??  Why would the plugin provide an option to remove a world which would only end up causing the server to fail?  I did not test this command for obvious reasons. :-)  
  
  
## **Area Commands**  
Area commands are used to mark sections of a residence and name them.  For example, if you have a Super Store with multiple departments, you could create the residence named SuperStore and use the **/res area add SuperStore FoodDept** to show where the food department is within the residence.  
You must first select the Primary and Secondary coordinates for the area being **added **or **replaced**.  You are charged for creating areas within a residence.  
  
**/res area add** [_ResidenceName_] [_AreaName_] - adds an area to the residence.  Cannot overlap more than one residence.  
**/res area list** [_ResidenceName_] [_PageNumber_] - lists all area names for the residence.  Paging is available if more than 6 areas are defined.  
**/res area listall** [_ResidenceName_] [_PageNumber_] - lists all Area Names, coordinates and size for the residence.  Paging is available if more than 6 areas are define.  
**/res area remove** [_ResidenceName_] [_AreaName_] - removes/deletes an Area Name from the residence.  
**/res renamearea** [_ResidenceName_] [_oldAreaName_] [_newAreaName_] - renames an existing area of a residence to a new name.  
**/res area replace** [_ResidenceName_] [_AreaName_] - replaces an existing Area Name with a new Area Name for the new coordinates.  
