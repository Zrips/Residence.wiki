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
**/res version** - list plugin version information.  

## **Flag Commands**  
Flags defaults are located in the flags.yml file which enables the usage of flags and set defaults for newly created residences.  The flag names cannot be changed or localized (different languages), only enable/disable the use of the flag.  This section is not the same as /res lists commands.  Actions taken using commands below are executed immediately.
**/res gset** [_GroupName_] [_FlagName_] [_true_/_false_/_remove_] - set flags on different groups.  
**/res lset** [_blacklist_/_ignorelist_] [_material_] - add/remove a material (block) from the residence's blacklist / ignorelist.  
**/res lset info** - list the Residence's blacklist/ignorelist settings.  
**/res pset** [_PlayerName_] [_FlagName_] [_true_/_false_/_remove_] - set flags on different players.  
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
**/res expand** [_amount_] - Expands existing residence you are standing in the direction you are facing by specified amount.  
**/res contract** [_amount_] - Contracts existing residence you are standing in the direction you are facing by specified amount.  
**/res default** [_residence_] - Restores residence to default flags.  
**/res give** [_residence_] [_player_] - Gives residence to another player. Player must be online and you have to own the residence.  
**/res message** [_residence_] [_enter_/_leave_] [_message_] - sets a enter or leave area message. You can omit the [_residence_] argument if you are standing in it.  
**/res message** [_residence_] **remove** [_enter_/_leave_] - removes a enter or leave message.  
**/res mirror** [_source_] [_target_] - mirrors permissions from one residence to another. You must be owner of both to do this.
**/res rename** [_OldName_] [_NewName_] - Rename a residence. For subzones, OldName must the full name (parent.subzone), while NewName is only the new name.  
**/res renamearea** [_residence_] [_OldName_] [_NewName_] - Rename a physical area attached to a residence.  
**/res tp** [_residence_] - teleport to a residence location. Use **/res tpset** first to set the tp location for players to go to.  
**/res tpset** - set the exact teleport location in your residence including where you are facing.  
**/res unstuck** - moves you outside the protected area your in when you are unable to move.  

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

## **Admin Commands**  
**/resadmin lease set** [_residence_] [_#days_/_infinite_] - sets a lease on a residence to expire in # days or to never expire.  
**/resadmin removeall** [_player_] - remove all residences owned by a player.  
**/resadmin setowner** [_residence_] [_player_] - change a residences owner to another player.  
**/resadmin server** [_residence_] - set a Residence to server owned.  
**/resload** - Loads the residence plugin. NOTE Any changes in res.yml will not be overwritten. Use this setting if you recently added/changed res.yml and want to push the changes to the server.  
**/resreload** - Reloads the residence plugin. NOTE Will overwrite any changes in the res.yml to the settings originally loaded with the plugin/server. Do not use if you added/changed anything in res.yml. Use **/resload** instead.  
**/resworld remove** [_world_] - Removes every residence in a world. NOTE: Be very careful with this as it will remove all residences saved in the specified world and CANNOT be undone.  

## **Console Commands**
**res listall -a** - Provides a complete listing of all residences without pagination. Note: If your world has thousands of residences, it could cause slight lag until the list completes.  
**res listall** - provides a complete listing of all residences with pagination.  In game, there will be six (6) residences per page and in console, there will be twenty (20) residences per page.  Each will show Page # of ### at the top of each page.  
...  
...  
## **Flag Names**  
Setting the Flag Value to **true**, allows the action.  
Setting the Flag Value to **false**, denies the action.
Setting the Flag Value to **enable**, allows the use of that feature. These flags always require a second flag setting.  
Setting the Flag Value to **disable**, denies the use of that feature.  These flags always require a second flag setting.  
Setting the Flag Value to **remove**, removes that flag setting from a residence (regardless of previous value).  

**admin** - gives a player permission to change flags on a residence.  
**animalkilling** - allow or deny animal killing.  
**animals** - allow or deny animal spawns.  
**anvil** - allow or deny use of an anvil.  
**backup** - allow or deny riding a horse in a residence.  
**bank** - allow or deny deposit/withdraw money from a residence bank.  
**beacon** - allow or deny interaction with beacon.  
**bed** - allow or deny players use of a bed (sleep).  
**brew** - allow or deny players using a brewing stand.  
**bucket** - allow or deny bucket filling or emptying.  
**bucketempty** - allow or deny empty buckets.  
**bucketfill** - allow or deny filling a bucket with any liquid.  
**build** - allow or deny building anything in a residence.  
**burn** - allow or deny Mob combustion in a residence.  
**button** - allow or deny players using a button.  
**cake** - allow or deny players eating cake.  
**canimals** - allow or deny custom animal spawns.  
**chat** - allow or deny joining chat room in a residence.  
**chorustp** - allow or deny teleporting to a residence with chorus fruit.  
**cmonsters** - allow or deny custom monster spawns.  
**command** - _ENABLE_ or _DISABLE_ comamnd block use in residences.  Use with commandblock flag.  
**commandblock** - allow or deny command block interaction.  
**container** - allow or deny use of furnaces, chests, dispensers, etc...  
**coords** - hides residence coordinates.  
**craft** - grants table, enchant and brew flags.  
**creeper** - allow or deny creeper explosions.  
**damage** - allow or deny all entity damage in a residence.  
**day** - sets day time in residence.  
**decay** - allow or deny decaying in a residence.  
**destroy** - allow or deny destruction of blocks, overrides the build flag.  
**diode** - allow or deny players use of redstone repeaters.  
**door** - allow or deny players opening/closing of doors and trap doors.  
**dragongrief** - allow or deny ender dragon block griefing.  
**dryup** - allow or deny land from drying up.  
**dye** - allow or deny sheep dyeing.  
**egg** - allow or deny interaction with dragon egg.  
**enchant** - allow or deny players using enchantment tables.  
**enderpearl** - allow or deny teleporting to a residence with enderpearl in hand.  
**explode** - allow or deny explosions in a residence.  
**feed** - allow or deny feeding occupants.  
**fireball** - Allow or deny fire balls.  
**firespread** - allow or deny fire spread.  
**flow** - allow or deny liquid flow.  
**flowerpot** - Allow or deny interaction with flower pot.  
**glow** - allow or deny players glowing when entering a residence.  
**grow** - allow or deny plant growing.  
**healing** - allow or deny healing its occupants.  
**hidden** - allow or deny residence from list or listall commands.  
**hook** - allow or deny fishing rod hooking of entities.  
**hotfloor** - allow or deny damage from walking on magma blocks.  
**iceform** - allow or deny ice forming.  
**icemelt** - allow or deny ice melting.  
**ignite** - allow or deny fire ignition.  
**jump2** - allow or deny player jumping up 2 blocks.  
**jump3** - allow or deny player jumping up 3 blocks.  
**keepexp** - allow or deny players keeping experience after death.  
**keepinv** - allow or deny players keeping inventory after death.  
**lavaflow** - allow or deny lava flow, overrides flow.  
**leash** - allow or deny animal leashing.  
**lever** - allow or deny players use of levers.  
**mobexpdrop** - allow or deny mob dropping experience on death.  
**mobitemdrop** - allow or deny mob dropping items on death.  
**mobkilling** - allow or deny mob killing.  
**monsters** - allow or deny monster spawns.  
**move** - allow or deny movement in the residence.  
**nanimals** - allow or deny natural animal spawns.  
**night** - sets night time in residence.  
**nmonsters** - allow or deny natural monster spawns.  
**nodurability** - allow or deny item durability loss.  
**nofly** - allow or deny fly in residence.  Fly permission must be enabled on server for this to take effect.
**nomobs** - allow or deny monsters from entering a residence.  
**note** - allow or deny players use of note blocks.  
**overridepvp** - allow or deny override any plugin with pvp protection.  
**piston** - allow or deny pistons from pushing or pulling blocks in the residence.  
**pistonprotection** - _ENABLE_ or _DISABLE_ piston block move in or out of residence - also requires piston flag.
**place** - allow or deny placement of blocks, overrides the build flag.  
**pressure** - allow or deny players use of pressure plates.  
**pvp** - allow or deny pvp in the residence.  
**rain** - Sets weather to rainy in residence.  
**redstone** - Gives lever, diode, button, pressure, note flags.  
**respawn** - allow or deny automatically respawning a player.  
**riding** - allow or deny riding a horse.  
**sanimals** - allow or deny spawner or spawn egg animal spawns.  
**shear** - allow or deny sheep shearing.  
**shop** - adds residence to special residence shop list.  
**smonsters** - allow or deny spawner or spawn egg monster spawns.  
**snowball** - allow or deny snowball knockback.  
**snowtrail** - allow or deny snowman snow trails.  
**spread** - allow or deny block spreading.  
**subzone** - allow or deny a player to make subzones in the residence.  
**sun** - Sets weather to sunny in residence.  
**table** - allow or deny players to use workbenches.  
**tnt** - allow or deny tnt explosions.  
**tp** - allow or deny teleporting to the residence.  
**trade** - Allow or deny villager trading in residence.  
**trample** - Allow or deny crop trampling in residence.  
**trusted** - gives build, use, move, container and tp flags.  
**use** - allow or deny use of doors, lever, buttons, etc...  
**vehicledestroy** - allow or deny vehicle destroy.  
**waterflow** - allow or deny water flow, overrides flow.  
**wspeed1** - Change players walk speed in residence to 0.25.  
**wspeed2** - Change players walk speed in residence to 1.0.  
...  
...  
**more to come**  

