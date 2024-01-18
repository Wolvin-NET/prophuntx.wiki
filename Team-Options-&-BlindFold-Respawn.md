## 1. Team Options
There are Two Modes you can use to play Prop Hunt: X2Z Dynamically or Play casually: 
- Original Classic Team Balance mode 
- Team Shuffle/Rotation mode (from Enhanced Plus+)

This section will explain how do they work and how to enable them. But first, Team Balance is required in order to enable these feature.

### A. Team Balance
Starting from 18.01.24 Revision update, by default Teams will always balanced when the round has been restarted. This mode is already enabled by setting `ph_enable_teambalance` ConVar to 1. Disabling the team balance will make your team unbalanced and act as Oldest Version of Classic Prop Hunt so that Teams can have different player count. Enabling this will prevent this behaviour.

By Default, before Revision 18.01.24 the mode will automatically used for Team Shuffle/Rotation mode, in other terms "_Half Hunter vs Full Props_". By Enabling `ph_team_balance_classic` (Previously `ph_originalteambalance`) will Disable Team Shuffle/Rotation mode and instead will change into Original Classic Team Balance where Older version of PH:X/2Z/E is used to be.

To enforce all players to Join to any Balanced Team you can use ConVar `ph_force_join_balanced_teams` to `1`. ⚠ Note: Disable this when Team Shuffle/Rotation is enabled!  
**🐞BUG:** This can ocassionally cause bug to happen: when `ph_enable_teambalance` is `0`, Hunter selection will get locked. This has been fixed in Revision 18.01.24 but We still recommend to not enable this ConVar when Team Balance is Disabled **AND** when Team Shuffle/Rotation is Enabled!

### B. Enabling Original Classic Team Balance / Team Shuffle Rotation mode
To enable Original Team Balance, you just simply set `ph_team_balance_classic` to `1` and Team Shuffle/Rotation mode will be disabled. To enable Shuffle Team you can just simply set to `0` again. There are few other options when Enabling Team Shuffle/Rotation mode:
#### ⚠ WARNING: You must set `ph_force_join_balanced_teams` to `0` to prevent you from getting locked on Team Selection screen!
- `ph_rotateteams`: Disable Shuffle (Randomized) but Rotate Players Instead, which means every player will have their turn if Rotation mode is enabled
- `ph_huntercount`: Number of Hunters count needed in order to Team Shuffle to work. `0` will set automatically. Value Ranged from `1` to `<Max Total Players>`
- `ph_preventconsecutivehunting`: Prevent players from being a Hunter Twice/Multile Times (**Shuffle Mode** only!)
- `ph_forcespectatorstoplay`: Force all spectators to play by including them when balancing teams.

All options can be accessed via Prop Hunt Menu under "Enhanced Plus Settings" category. [Please Consult to this guide on how to access it](https://github.com/Wolvin-NET/prophuntx/blob/master/Prop_Hunt_Menu_Guide.md#6-enhanced-plus-settings)