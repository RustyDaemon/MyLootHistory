## 2.10.1

- Updated for Retail 12.1.7.

## 2.10.0

- The settings are down to five pages. **Keep history for** and **Clear data** moved onto **Statistics**, with the website address; the Data, Debug and FAQ pages are gone.
- The report's quality filter is now always a minimum: the **Exact item quality** checkbox is gone. Sort by the Quality column to see one tier together.
- **Clear data** says in chat that your history was erased.
- The settings reopen on the page you left, even after an update moves the pages around.

## 2.9.0

- A `/reload`, or logging back in within 15 minutes, keeps your session going instead of starting a new one. The time you were logged out never counts against gold per hour. **Keep the session over a reload** turns it off.
- **Clear data** also erases your saved sessions and starts a fresh one.
- **Ignore items with 0 sell price** now says what it does: such items are not recorded at all (their drop alert still shows).

## 2.8.0

- Auction Bourse is a new **Price source**: with it installed, the market column, totals, gold per hour, the CSV and drop alerts use its auction prices. WoW Forever only.
- **Price source** no longer says "Needs Auctionator": both auction addons are listed, and a missing one falls back to vendor prices.

## 2.7.0

- The session clock pauses while you're away or resting in an inn or city, so gold per hour stays honest. The HUD shows a pause mark and the time card says so.
- Loot picked up while paused is still recorded, just left out of the per-hour figures.
- **Pause while away or resting** turns it off and counts every minute again.

## 2.6.1

- Behind the scenes: the Rusty addons' shared toolkit is brought up to date. Nothing changes in game.

## 2.6.0

- The report window is resizable by default. **Resizable window** in the settings still turns it off.
- With every column on, item names stay readable: Looted, Character, Zone and From narrow first, and the window keeps a minimum width that fits them all.
- Starting a new session from the Session card or the HUD's right click asks first. `/mlh session reset` still starts one at once.
- The gold row has a tooltip: the coins you picked up, the gold from quest rewards and the total, for the time and zone shown.
- An empty report says why: nothing looted yet, filters hiding everything, or every item hidden.
- The From column sorts A to Z first, row tooltips open on the side of the window with room on screen, item tooltips mention right-click to hide an item, and the Q column's tooltip says Quality.
- Borders no longer lose a side, or all four, at some UI scales.

## 2.5.1

- The **Pixel font** option says which languages the font covers: English, German, French, Spanish, Portuguese and Italian. Item names in Russian, Korean or Chinese still need the game's font.
- With **Pixel font** on, text now falls back to the game's font if the pixel font can't be loaded, instead of disappearing.
- After updating, restart the game rather than reloading the UI: the pixel font has moved, and the game only finds new files when it starts.

## 2.5.0

- My Loot History has a page of its own in the game's options (AddOns tab), drawn in the same style as the report: your current session at a glance, buttons to open the settings or the report, and the slash commands.
- A smaller download: two bundled libraries that were only there to put a button in the game's options are gone.
- Gold per hour in the report, the HUD and broker displays is no longer worked out from your whole history every second, so a long history costs less while you play.
- The CSV export window scrolls with the addon's own scrollbar, like the rest of its windows.

## 2.4.1

- The addon's own pixel font is available as an option: "Pixel font" in the General settings draws the report, the HUD and the settings in it. The game's font stays the default, since the pixel font only has English letters and item names in other alphabets or with accents would not show correctly. Changing it offers to reload the UI, which is when it takes effect.
- Updated for patch 12.1.5.

## 2.4.0

- Quest rewards are tracked. The gold a quest pays is recorded, and the items and currencies that arrive with it are put down to the quest, with its name in the From column and the tooltip. World quests and bonus objectives count too. They are part of your history and the report, but are left out of the session's gold per hour, items per hour and value, so a round of world quests does not make a farming spot look better than it is. "Count quest rewards in gold per hour" in the Report settings puts them back in.
- Fixed upgraded drops: an item that drops above its base item level (302 → 323) or at a better quality is now recorded with its own link, quality and price instead of the base item's. Each drop of one item is valued at what it actually was, in the report, the CSV, the HUD and gold per hour, and auction house prices are looked up for that exact drop. The row shows its best drop, and with "Show additional tooltip data" on, the tooltip breaks the quantity down by item level.
- Loot recorded before this version keeps the value of the link it was first recorded with, rather than the base item's.
- Items can be hidden. Right-click a row in the report and choose "Hide this item" to keep junk you do not care about out of the way. A hidden item stays out of the report, the CSV, the activity graph, gold per hour and drop alerts, and the footer says how many are hidden. Its loot is still recorded, so nothing is lost: the new Hidden items page in the settings lists them, and Unhide brings the whole history back. The list is shared by all your characters.
- Share a session in chat. The new chat button in the report's title bar, or `/mlh share`, posts one line: how long you farmed, how many items, the gold and gold per hour, and the item that paid most, linked. The button lets you pick the channel; the command goes to your group, or only to you when you are solo, unless you name one: `/mlh share guild`, `say`, `party`, `raid` or `instance`.
- Drop alerts say what a drop means for your collection: "New appearance" on gear whose look you have not collected, and "Already owned" on a mount, pet or toy you already have, so a duplicate no longer looks like a big moment.

## 2.3.0

- The settings have a window of their own, drawn the same way as the report rather than with the default option widgets: the same dark panel and gold accent, a sidebar with General, Report, Drop alerts, Data, Debug, Statistics and FAQ, and a page that scrolls. It remembers where you left it and which page you were on, and closes on Escape.
- Sliders come with a box beside them, so you can type an exact value. "Worth at least (gold)" takes a typed value past the end of its slider, up to 1,000,000.
- A setting that depends on another one is greyed out until that one is on, such as Lock the HUD while the HUD is off.
- Asking before removing old history or clearing your data is a dialog in the same style, with buttons that say what they do. Enter never confirms it, and cancelling or pressing Escape puts the previous setting back.
- The gear in the report, right clicking the minimap button, `/mlh config` and the addon's entry in the game's AddOns options all open the new window.

## 2.2.0

- Added drop alerts: when you loot something worth noticing, a small toast pops up with the item, why it counts and what it is worth, so a good drop never gets lost in the chat. A mount, pet or toy always counts. So does anything of the quality you pick (Epic by default) and, if you set one, any drop whose whole stack is worth at least a gold amount you choose. Up to three toasts stack under the HUD, or near the top of the screen when the HUD is off. Hover a toast to keep it on screen, click to dismiss it, or Shift+click to link the item in chat. Sound and a chat line are optional. A Preview button in the new "Drop alerts" settings shows where toasts appear. Alerts are on by default.
- Mounts and pets you cannot sell to a vendor still get an alert, even with "ignore items with zero price" on.
- Broker displays such as Titan Panel, ElvUI and ChocolateBar now show your current session's gold per hour, updated every two seconds. The minimap button is unchanged.

## 2.1.3

- Added WoW Forever support (Interface 16001). The same download works on Retail and Forever.
- Right-click a row in the report to show only loot from one of the zones it dropped in. Right-click any row again to go back to all zones.
- An open report now refreshes when old history is removed by the "keep history for" setting.

## 2.1.1

- Fixed coin tracking when gold, silver or copper denominations are absent from a loot message.
- New sessions identify their loot explicitly, preventing duplicate counts when resetting within the same second. Existing saved sessions remain readable.
- The open report now refreshes within one second of new loot or a session reset, preserving its filters and scroll position.
- Currencies appear only on the Currencies tab and in its export. Removed the obsolete option to show them below items.

## 2.1.0

- The report has a Currencies tab. Every currency the filters select gets a row of its own with what you earned in that window, what that is an hour, what you are carrying now, and a bar showing how close the weekly or seasonal cap is - so "how many crests before the cap" is one click rather than four addons. The tab follows the same date range, session, zone, search and scope as the item table, keeps its own sort, and exports its own CSV.
- Added a session HUD: a small bar with the three live numbers - elapsed time, items per hour and gold per hour - that sits on the screen without the report being open. Drag it where you want it, lock it in place, left click it for the report and right click it to start a new session. Switch it on in the settings or with `/mlh hud`; it is off until you ask for it.

## 2.0.1

- The addon's site is in the addon now: the FAQ page in the settings has the address in a box you can select and copy, and `/mlh web` prints it in chat.
- Added `/mlh help`, which lists what the slash command can do.

## 2.0.0

- The report can show every character on the account at once. Switch "Show loot from" to All characters and an item three alts have looted is one row, with a Character column saying who found most of it and the full breakdown in the tooltip. Nothing is moved between characters: each one's history stays where it has always been, and the account view simply reads all of them.
- Sessions are kept. The one you are in is filed when you start a new one or log in again, and the session picker beside the date range lets you go back to it: last night's farm, with its own duration, its own items and its own gold. A session stores only the window it covered, so what it was worth is always worked out from the loot itself and can never drift.
- Loot now remembers where it came from: the creature it dropped off, the container it was in, or that it was crafted or gathered. There is an optional "From" column for it, and the item tooltip lists every source. Recording it can be switched off, and only loot picked up from now on can carry it.
- Auction house prices are a column of their own instead of replacing the vendor price, so both are visible at once, and the footer totals each of them.
- Fixed the filter controls running outside the window: they now flow onto a second line when the window is too narrow to hold them on one.
- Fixed the value and zone columns touching, and the sort arrow drawing as an empty box.
- Fixed two errors in the new window: the search box and the export window on some clients, and the date range control on every one of them.
- Fixed the report erroring on All characters when one of your characters last looted under a very old version. Those records are brought up to the current shape - quantity, date and zone all kept - the first time they are read.
- Fixed an error when hovering a unit the client will not let addons read, such as a quest object in a delve. It is skipped instead of being named.

## 1.5.0

- The report is a new window, drawn by the addon rather than assembled out of default widgets: a dark panel with the session across the top as four stat cards, the loot beneath it, and a footer that says what the view adds up to.
- Added an activity graph: one bar an hour for the last day, so you can see when you were earning and not only how much.
- Every row now carries a bar showing what share of the value it is, so the three things paying for the session are visible at a glance.
- The date range is a row of buttons instead of a dropdown, so switching between Today and This reset is one click.
- The item name, its zone and its dates share a row now, and the columns you have switched off move under the name instead of disappearing.
- Rows are recycled as you scroll, so a character with thousands of items opens as fast as a new one.
- The window remembers where you left it and how big it was.
- Searching hides the coins and the currencies that do not match, so a search matching nothing now says so.
- Settings that change what the report draws take effect immediately, with the report open.
- Fixed an error when hovering an item stored by an old version with no item link.
- Fixed the row highlight never appearing.

## 1.4.0

- Added a "keep history for" setting. Loot older than the chosen window is dropped on login, so the saved data stops growing forever. It is off by default: everything is kept until you say otherwise.
- Settings: retention and Clear data now live under a Data group of their own, instead of under Debug.
- Fixed an error on looting when the item link could not be read.
- Auction house prices are looked up by item link first, so gear and anything with bonus IDs is priced instead of falling through to its vendor value.
- A value that is still the vendor price under an auction house source is greyed, so it no longer reads as a market price.

## 1.3.0

- Added a live session line to the report: elapsed time, items per hour and gold per hour. Click it to start a new session.
- Item tooltips anywhere in the game now show how many you have looted before, and when.
- Currencies are tracked: Valorstones, Crests, Flightstones and the rest, with their zones and times.
- Optional Auctionator prices for the value column and the gold per hour figure.
- The CSV export now covers currencies too.

## 1.2.0

- Added a search box and sortable columns to the report. Your search text and sort order are remembered.
- Added a zone filter, an optional zone column and a per-zone breakdown in the tooltip.
- Added a value column, so the gold each row is worth is visible without hovering.
- Added a CSV export button.
- The report window now sizes itself to the columns you have switched on.

## 1.1.1

- Every kind of loot is tracked now: stacks, items pushed straight into your bags, and things you craft or gather.
- Stack sizes are recorded correctly on non-English clients.
- The report opens and filters faster on characters with a lot of history.
- Removed two settings that could never do anything.

## 1.1.0

- Updated to 12.1.0 (Interface 120100).
- Fixed report quantities: a row shows the number of items looted, not the number of times you looted them. The sell price summary was understated for stacks and is now correct.
- Fixed items looted on a cold cache being stored without a name, icon or quality.
- Fixed an error on money loot on some locales.
- Dropped the Classic and Wrath builds.

## 1.0.5

- Updated to 11.0.5.

## 1.0.4

- Updated to 11.0.2.

## 1.0.3

- Updated to 10.2.7.

## 1.0.2

- Updated to 10.2.5.

## 1.0.1

- The addon now adds itself to a compartment section.
- Added settings button in the report window.

## 1.0

- First public release.
