Access:
* Start a session as Master Looter
* or `/rc test` as the Group Leader/Master Looter or alone


A module that grants the Master Looter an overview of the items to include in a session before starting it. This will only be shown if testing, or if the ["Auto Start"](Options#looting-options) option is disabled.

---

<p align="center">
[[https://github.com/evil-morfar/RCLootCouncil2/wiki/img/Session_frame.png|alt=session-frame]]
</p>

---

1. **Start Button**  
Start this session with the shown items.
2. **Close Button**  
Closes the window and discards the session.
3. **Award Later**  
If checked, clicking start will loot all items to the Master Looter to be awarded later. Start a new session with these items with "/rc award". Can only be used when it's naturally possible, i.e. not when testing.  
If unchecked, clicking start will start a normal session.
4. **Delete Column**  
Click to remove an item from the session.
5. **Icon Column**  
The icon of the item. Works like any other item icon and can be shift-, ctrl-clicked etc.
6. **Item Level Column**  
Shows the ilvl of the item and any bonuses on the item.
7. **Item Name Column**  
Shows the name of the item, along with the name of the player currently holding the item, if any.


The session frame can be used to show and edit the list of items before starting a session. It's always shown before session start during tests and when  ["Auto Start"](Options#looting-options) is disabled. If ["Auto Start"](Options#looting-options) is enabled the session frame won't show up, as the session starts automatically.

When opening the WoW loot list the session frame is normally (see ["Auto Loot"](Options#looting-options)) populated by the items RCLootCouncil detects as being lootable (see ["Loot Everything"](Options#looting-options), ["Autoloot BoE"](Options#looting-options) and ["Ignore Options"](Options#ignore-options)). The list of items can be sorted automatically (see ["Sort Items"](Options#looting-options)). Items not present in list can be (re)added by alt-clicking on an item (see ["Alt click Looting"](Options#looting-options)). Alt clicking can also be used if the session frame isn't shown, as long as other settings would allow the player to start a session.

The order of the items in the session frame also determines the order the items will have in the voting- and loot frame. Normally, only the Master Looter/Group Leader will ever see the session frame.
