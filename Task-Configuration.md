# Task configuration
Tasks are where you fine tune your setup for the task, you should have most of the gear setup/logic setup in the one you inherit from.

# Gear setup

Refer to [this](https://github.com/PTYB/SlayerIssueTracker/wiki/Gear-setup#gear-setups) for more information.

Gear setups are largely the same as above, although only the differences are tracked and by default we add specific items for tasks.

## Task inheritance 

Tasks all inherit from one of the base gear setups, this way you don't have to modify every single task every time you want to upgrade gear.

### Example (Multi step)

Lets say I want to use ranged, so I setup the ranged gear set with some green dragonhide with maple shortbow. So I get a task with blue dragons and I need to use an antifire shield so I don't die, in this case I would configure the task to use a bone crossbow with an antifire shield. This way other tasks will still use the maple shortbow and blue dragons can be customized

Base equipment

![image](https://github.com/PTYB/SlayerIssueTracker/assets/80309041/769d4436-404e-4b74-bc50-b87f8ab8a350)

Blue dragons

![image](https://github.com/PTYB/SlayerIssueTracker/assets/80309041/b5c7180d-84ea-4ea9-80fa-3b92333b33d2)


Now lets say I have achieved 50 ranged now and I can now wear blue d'hide. Instead of modifying it everywhere I can just change it in the base and unless I have specifically changed gears in the task all of them will now wear blue d'hide

Base equipment

![image](https://github.com/PTYB/SlayerIssueTracker/assets/80309041/0ad81cf9-86f1-4ca5-97d3-b8b928cd8493)

Blue dragons(No modifications)

![image](https://github.com/PTYB/SlayerIssueTracker/assets/80309041/50eb5ee5-fa0d-4817-a608-d5c5d302826c)

## Default items/gear

Default items/gear are inserted to make the initial configuration easier on the end user. You can override these in the gear setup by removing them or specifying your own slots/inventory

 - Bank
         - Currently it is nearest to the task distance wise
 - Task specific items
	 - EG Rock hammer for gargoyles
 	 - Antifire shield for dragons