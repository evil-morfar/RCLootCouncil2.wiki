All **RCLootCouncil** chat commands are preceded with **/rc** (or */rclc*).

Example : */rc help*

Many chat commands have multiple shorthand syntaxes listed after *alt:*.  
Some commands takes additional arguments listed in **bold**. Arguments between brackets **[ ]** are optional while all others are required. Arguments are always separated with a space.

Commands marked with a **+** are only available when being registered as the Master Looter for your group, i.e. when you're ungrouped, or being the Group Leader and/or Master Looter of the group.

* [help](#help)
* [config](#config)
* [council](#council)
* [version](#version)
* [history](#history)
* [sync](#sync)
* [trade](#trade)
* [open](#open)
* [reset](#reset)
* [whisper](#whisper)
* [test](#test)
* [fulltest](#fulltest)
* [add](#add)
* [award](#award)
* [list](#list)
* [remove](#remove)
* [clear](#clear)
* [start](#start)


## Commands

#### help
alt: *' ' (blank)*  
Prints the list of commands along with a short explanation. The list is also shown if a non-existent command is entered.

---
#### config
alt: *c*  
Opens the [RCLootCouncil Options](Options).

---
#### council
Opens the [RCLootCouncil Options](Options) to the [Council Tab](Options#council).

---
#### version
alt: *ver* or *v*  
**[any]**    
Opens the [Version Checker](Version-Checker). If any argument is added it instead prints any outdated client registered in your current group or guild.

---
#### history
alt: *his* or *h*  
Opens the [Loot History frame](Loot-History).

---
#### sync
Opens the [Synchronizer Frame](Synchronizer).

---
#### trade
Opens the [TradeUI](TradeUI).

---
#### open
Opens the [Voting Frame](Voting-Frame) if available and accessible.

---
#### reset
Resets all RCLootCouncil frames to their original position.

---
#### whisper
Shows a quick guide on how the [whisper system](Options#response-from-chat) works.

---
#### test+
**[number]**  
Starts a test session with a **number** of items (or 1 if not provided) selected randomly from an internal item list.

---
#### fulltest+
alt: *ftest*  
**[number]**  
Same as [test](#test), except the items are selected randomly from the latest raid in the Encounter Journal.

---
#### add+
**[owner,] item1 or "bags" or "all" [, item2, item3, item4, ...]**  
If the first argument is `bags` or `all`, all items in your bags with a trade timer in their tooltip are added to the session frame. If not, it's assumed you're linking specific items:

Add **item**(s) (as produced by shift-clicking an item) to the [session frame](Session-Frame). Several items can be added at once, and doesn't have to have a space between them.
If `owner` is supplied, the items are added with that player as the owner for all intents and purposes. `Owner` must be a player in your group.

---
#### award+
Starts a session with looted items tagged for [award later](TODO link).

---
#### list+
Prints a list of all items in your bags that either are awarded, or should be awarded later.

---
#### remove+
**number1 [,number2, number3, number4, ...]**  
Removes items from the list gathered with [/rc list](#list). Each **number** provided will remove the item indexed at that number.

---
#### clear+
Removes all items from the list gathered with [/rc list](#list).



---

#### start+

Starts the addon with you as the Master Looter - essentially the same as when entering a raid. Depending on your [usage settings](Options#general) you'll either get the usage pop-up or automatically be set as the Master Looter.

---

*Installed modules might add more commands not documented here.*
