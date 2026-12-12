# Aardwolf-Scripts
MUSHclient Scripts for Aardwolf

Some scripts require dependencies, which you will need to ensure you add to your MUSHclient directory.

Issues, requests, questions, let me know. You can reach me on Aardwolf as Arcidayne, or use the Issues feature here.

*Many are going through some mid-life crisis and have been removed for potential revamps/changes/upgrades/retirement. Sections will be updated with more info over time.

# Aardwolf Clock

This displays an analog clock that is in sync with the tick timer. It displays the current Aardwolf time, changes the background depending on if it's day or night, shows you sunrise and sunset, displays the seasons as well as the damage type and how much time is left in the season. It also functions as a visual tick timer so you know how close you are to the next tick. Eventually, it'll allow for 3 moons to be displayed, and you will be able to toggle different information if you want.

## Auction Utilities

A window for the Aardwolf marketplace and auctions, with guardrails to help you avoid expensive typos.

**Browse the market.** Type `lbid` and the list opens in its own window instead of scrolling past. Sort by any column, search by name, or filter to items ending soon, items with no bids, showcase items, items you're watching and items where you're the high bidder. Showcase items stay grouped at the top, and time left counts down as you watch.
<a href="https://zipline.arcylix.net/u/Fua6l9.png"><img src="https://zipline.arcylix.net/u/Fua6l9.png" alt="Market list window" width="400"></a>

**Check out an item.** Click a row, or type `lbid <number>`, to see its full stats in a window sized to fit, along with when the auction ends. You can bid, proxy bid, buy out, watch the item or open its bid history from there. Clicking the number in an auction or market announcement opens it too.

<a href="https://zipline.arcylix.net/u/WIDav9.png"><img src="https://zipline.arcylix.net/u/WIDav9.png" alt="Item info window" width="400"></a>

<a href="https://zipline.arcylix.net/u/R24HNY.png"><img src="https://zipline.arcylix.net/u/R24HNY.png" alt="Item history window" width="400"></a>

**Bid with confidence.** Bid prompts show the current bid and, for gold marketplace and regular auctions, fill in the minimum for you. Every bid made from the window is confirmed with the full amount written out, and you're warned if it's far above the current price.

**Keep an eye on things.** Watch an item to hear about new bids when the list refreshes, and to get an alert shortly before it closes.

**Type less with `safe`.** Put `safe` in front of a command and use `k`, `m` or `b` for large numbers: `10k` is 10,000 and `1m` is 1,000,000. Commas work too. It isn't just for bidding: `safe give 10m gold bob` sends `give 10000000 gold bob`.

Type `aucutils` to open the window, or `aucutils help` for all the commands.
  
# Contrast Picker
  
A fun little plugin I wrote to help me determine what colors best mesh together when creating backgrounds and colored text. It's a simple plugin, too. You type 'contrast <color>' and it'll display the backrounds your color shows best in. Then you can utilize it in ColourNote().
  
# Epic Groups Not Here
  
A simple plugin to check who is in your group but not in the same room as you.
  
# Note Write Helper -- being reworked
  
This plugin lets you write paragraphs in an edit box without having to worry if you've gone past the line limit as it will format it for you automatically. However, for blank lines, you do have to add something (usually a blank space or @w will suffice). It will not work if you're posting a long link, so you'll have to go back and add that manually.

# Themed Tracker -- May strip the history components from SnD Revamp to revitalize this.

Simply keeps track of your quests and outputs them in a pretty format, based on colors of your choosing. Needs some bug fixes, however, but works nonetheless.
