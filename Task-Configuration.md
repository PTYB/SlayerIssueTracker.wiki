# Task configuration
Tasks are where you fine tune your setup for the task, you should have most of the gear setup/logic setup in the one you inherit from.

# Gear setup

Refer to [this](https://github.com/PTYB/SlayerIssueTracker/wiki/Gear-setup#gear-setups) for more information.

Gear setups are largely the same as above, although only the differences are tracked and by default we add specific items for tasks.

## Task inheritance 

Tasks all inherit from one of the base gear setups, this way you don't have to modify every single task every time you want to upgrade gear.

 For example 

 - Base the following specified
	 - Adamant scimitar
	 - Adamant defender
 - Task has the following specified
	 - Rune defender
 - Base changes to Rune scimitar
 - Task becomes
	 - Adamant scimitar
	 - Rune defender

## Default items/gear

Default items/gear are inserted to make the initial configuration easier on the end user. You can override these in the gear setup by removing them or specifying your own slots/inventory

 - Teleports for configured bank *(TODO)*
	 - Currently it is nearest to the task distance wise
 - Task specific items
	 - EG Rock hammer for gargoyles
 	 - Antifire shield for dragons