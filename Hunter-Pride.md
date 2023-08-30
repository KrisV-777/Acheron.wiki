When fighting other NPC, Acheron may decide to intervene in regular combat behavior and put them into a special "Defeat"-state, a state in which they are no longer able to engage in combat and will usually be ignored by other NPC as well. In this state, they are immune to damage and about as useful as if they were dead, but this doesn't have to be:  
Hunter's Pride is an ability that allows you to interact with these NPC in a variety of ways; to engage with such targets in some way or another.

# Native Options
By default, the Hunter Pride Menu offers a total of 4 options to engage with defeated actors:

- ***Rescue***: Uses the most effective potion in your inventory to rescue your target. This will free them from the defeat status.
- ***Plunder***: This will open the targets inventory, allowing you take everything out of it. This will count as an assault tho and alarm surrounding NPC.
- ***Execute***: Defeated actors are usually immune to damage. You can use this setting to kill them through their defeat status. (This is treated as murder)
- ***Drain (Feed)***: As a vampire, you may feed on defeated targets, killing them in the process. (This too, is treated as murder)
<br/><br/>
<p align="center">
  <img src="https://github.com/Scrabx3/Acheron/assets/83495911/e259abbe-ae78-4430-bdda-dfbab38b0fd8" />
</p>

# Custom Options
In addition, mod authors may add their own options to this menu, to expand on the things you can do. Addition of options can be temporary or permanent, so if you let's say wanted to Kidnap some specific NPC and only allow the option for one specific quest, you can do that!

## Creating an Option
Hunter Pride option's are registered through papyrus, using the `AddOption` function in `Acheron.psc`. This function takes 4 arguments:
- ***asOptionID***: An unique ID-String that is representing the option. Use as callback to get its internal ID or to remove the option again.
- ***asOptionName***: The options name, this name will be displayed to them when they hover/select the option. Supports localization the same way as SkyUI MCM do.
- ***asIconSource***: A file path, relative to 'Interface\\Acheron', leading to either a .dds, .png or .swf file with a icon to display.
- ***asConditions***: A json string compressed to a single line which lists all of the conditions to be allowed

### The Icon

### Conditions

## Reacting to Selection






