## **Flag Commands**  
Flags defaults are located in the flags.yml file which enables the usage of flags and set defaults for newly created residences. The flag names cannot be changed or localized (different languages), only enable/disable the use of the flag. This section is not the same as /res lists commands. Actions taken using commands below are executed immediately.
**/res check** [_ResidenceName_] [_FlagName_] [_PlayerName_] - checks the residence for a flag on the residence or a player flag in the residence. If you wanted to know if "tp" was allowed, you could use /res check MyResidence tp and if it were set, you would get a confirmation like "Flag tp applies to player zrips for residence MyResidence, value = True  
**/res clearflags** [_ResidenceName_] - removes all currently set flags in a residence.  
**/res flags** - this provides the player with a list of flags in the chat window which can be set on a residence or player. Using **/res set** with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.  
**/res gset** [_GroupName_] [_FlagName_] [_true/false/remove_] - set flags on different groups.  
**/res lset** [_blacklist/ignorelist_] [_Material_] - add/remove a material (block) from the residence's blacklist / ignorelist.  Player needs to know what blocks are validated for this option.  
**/res lset info** - list the Residence's _blacklist/ignorelist_ settings.  
**/res pdel** [_ResidenceName_] [_PlayerName_] - removes/deletes a player and its flags from the residence. It does not kick a player if they are still in the residence when the command is used.  
**/res pset** [_PlayerName_] [_FlagName__] [_true/false/remove_] - set flags on different players.  
**/res reset** [_ResidenceName_] - resets all the flags on a residence to their defaults. Very useful when trying to get something to work and want to start from scratch.  
**/res set** [_ResidenceName_] [_FlagName_] [_true/false/remove_] - set flags on residences. When standing in a residence, the residence name is not required. When the GUI option is enabled in the config.yml, using /res set with no arguments opens a GUI showing all the flags which can be set using the left/right mouse click.  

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
  
  
## **Flag Names**  
Setting the Flag Value to **true**, allows the action.  
Setting the Flag Value to **false**, denies the action.  
Setting the Flag Value to **enable**, allows using of that feature. These flags always require a second flag setting.  
Setting the Flag Value to **disable**, denies using that feature.  These flags always require a second flag setting.  
Setting the Flag Value to **remove**, removes the flag setting from a residence (regardless of previous value).  

**Examples:**  
To allow all players to "build" in a residence, add the build flag.  
**/res set** _Z-Castle_ **build true**  
To allow specific players to "build" in a residence, add the build flag.  
**/res pset** _Z-Castle johndoe_ **build true**  
To remove all flags from a residence for a specific player.  
**/res pset** _Z-Castle johndoe_ **removeall**  


**Flag Name** - **Description**  
***
**admin** - gives a player permission to change flags on a residence.  
**animalkilling** - allow or deny animal killing.  
**animals** - allow or deny animal spawns.  
**anvil** - allow or deny use of an anvil.  
**backup** - allow or deny riding a horse in a residence.  
**bank** - allow or deny deposit/withdraw money from a residence bank.  
**beacon** - allow or deny interaction with beacon.  
**bed** - allow or deny players use of a bed (sleep).  
**brew** - allow or deny players using a brewing stand.  
**bucket** - allow or deny bucket filling or emptying.  **REMOVED - DEPRECATED**  
**bucketempty** - allow or deny empty buckets.  **REMOVED - DEPRECATED**  
**bucketfill** - allow or deny filling a bucket with any liquid.  **REMOVED - DEPRECATED**  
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
**falldamage** - allow or deny fall damage in a residence.  When negated/denied, player will not suffer fall damage.  
**fallinprotection** - allow or deny falling blocks into a residence from above it.  (e.g. sand, gravel & from sand cannons).  Default is allow when set to true or removed.  
**feed** - allow or deny feeding occupants.  
**fireball** - Allow or deny fire balls.  Default is allow when set to true or removed.  
**firespread** - allow or deny fire spread.  Default is allow when set to true or removed.  
**flow** - allow or deny liquid flow.  Default is allow when set to true or removed.  
**flowinprotection** - allow or deny water flow into residence from outside.  Default is allow when set to true or removed.  
**flowerpot** - Allow or deny interaction with flower pot.  
**glow** - allow or deny players glowing when entering a residence.  
**grow** - allow or deny plant growing.  
**healing** - allow or deny healing its occupants.  
**hidden** - allow or deny residence from list or listall commands.  
**hook** - allow or deny fishing rod hooking of entities.  Default is allow when set to true or removed.  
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
**phantomspawn** - allow or deny phantoms spawning in residence.  
**piston** - allow or deny pistons from pushing or pulling blocks in the residence.  
**pistonprotection** - _ENABLE_ or _DISABLE_ piston block move in or out of residence - also requires piston flag.  Default is set to disabled when set to false or removed.  
**place** - allow or deny placement of blocks, overrides the build flag.  
**pressure** - allow or deny players use of pressure plates.  
**pvp** - allow or deny pvp in the residence.  Default is allow when set to true or removed.  
**rain** - Sets weather to rainy in residence.  
**redstone** - Gives lever, diode, button, pressure, note flags.  
**respawn** - allow or deny automatically respawning a player.  
**riding** - allow or deny riding a horse.  Default is allow when set to true or removed.  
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
**witherdamage** - allow damage from a wither inside a residence.  Default is deny when set to false or removed.  
**witherdestruction** - allow damage to blocks from a wither inside a residence.  Default is deny when set to false or removed.  Requires **explode** flag set to true when **withdestruction** is set to true.  
**wspeed1** - Change players walk speed in residence to 0.25.  
**wspeed2** - Change players walk speed in residence to 1.0.  