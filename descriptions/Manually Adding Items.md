Sometimes you want to manually add an item to a session. Here's a detailed how-to guide:

## The command
The group loader (*Master Looter in Classic*) can always add to a session or start a new with the `/rc add` command.
The command syntax is:

`add [owner] item[,item2...]`

This means, that `item` is required while `owner` and additional items (you may add more than one at once) are optional.

## Getting Started
You may use the `add` command at any time (you'll get an explanation if you can't). As a bare minimum you need to have an item you want to add. After that simply type `/rc add [item]` were `[item]` is the itemlink produced by shift-clicking an item or an itemID. This will add the item as if you're the owner, i.e. you're holding the item.

If you want to add multiple items at once, simply shift-click more items (note: the chat input usually have room for 2-3 items).

If someone else has the item, you might want to set them as the owner. The owner is registered in the loot history, and used in the [TradeUI](TradeUI) for automatic trading, so specifying the correct owner is useful. To specify the owner, simply type their name as the second argument, i.e. `/rc add Potdisc [item]`. Don't forget the spaces between the arguments!
