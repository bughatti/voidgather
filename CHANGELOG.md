# VoidGather Changelog

## 0.4.54 — 2026-12-26
- **WoW Forever: the Void network now keeps its trusted keepers up to date by itself.** Players who have shared confirmed data for a month become keepers, and keepers who stop playing drop out, so finding a helper on another layer keeps working as the network grows. Contributions are only recorded on each player's own PC.
- **WoW Forever: zone keepers now work for the Alliance too.**

## 0.4.53 — 2026-12-26
- **WoW Forever: everything you share now also travels over the Void swarm,** not only the shared channel: herb, ore and skinning spots, quest and dungeon finds, rares, layers and the rest. The swarm has no size limit and no channel a griefer can take over, so sharing keeps working as more players join. Each kind of data only goes to players who share that kind (quest data never reaches someone without a quest addon), and a spot still only counts once several different players report it.

## 0.4.52 — 2026-12-26
- **WoW Forever: layer hops between Void players work much better.** Your addon carries the Void layer engine, which now finds helpers through each zone's *keepers*: a few long-time Void players who know which Void players are on which layer. With Help others change layer on (as before), you're one of the players others can find.
- **The next Void network now runs for everyone,** beside the current one: a few short whispers a minute, never in fights, dungeons, raids or battlegrounds.
- If you've shared a lot with other Void players for a month, your addon may also help as a zone keeper. A chat line tells you when it starts; turn off "Help others change layer" to stop.

## 0.4.51 — 2026-12-26
- WoW Forever: after a /reload the Void online count no longer drops to just your hourly channel for a minute or two: the lobby is read again right away and its last count is shown until then.
- Under the hood: groundwork for the next version of the Void network (switched off for now: nothing changes for you).

## 0.4.50 — 2026-12-24
- WoW Forever: while you hold a random hourly channel, the Players online count also counts the players in your half's usual channel, so it shows the whole network again instead of only you.

## 0.4.49 — 2026-12-24
- WoW Forever, fixed (the random hourly channels from December 31): the known Void player who picks the next hour's channel no longer picks a second one after a /reload in the last minutes of the hour. The channel already picked is kept, also when the reload ends after the hour.
- WoW Forever, fixed: right after logging in, the channel a picker had just made could be dropped because the game hadn't shown its member list yet. It now looks again for a few seconds first.

## 0.4.48 — 2026-12-24
- **WoW Forever: the Void sharing network gets much harder to grief.** From December 31 each hour's channel gets a random name, picked by a known Void player who joins it first (so they own it and nobody can ban others there), and the name is passed to every Void player over hidden whispers. Until now anyone could work out the channel names from the public code, sit in them ahead of time and keep players out. Until the 31st nothing changes. After it, older versions stay on the old channels and share with fewer players: update every Void addon.
- A channel name sent by players the addon doesn't know yet is checked before you stay (is its owner a known Void player?), and players who send fake names are ignored for the rest of the hour. Bursts of fake whispers can't pile up or make you hop channels.
- Fixed: on WoW Forever the network read only your first name. It now uses your first name and surname, the way other players see you.

## 0.4.47 — 2026-12-23
- **WoW Forever: the Void sharing network is now two halves.** The shared channel had grown to about 240 players, and the game started turning late joiners away ("blocked" right after logging in, or after the network moved channels). Each player now uses one of two channels, picked from their name, and the two halves tell each other how many are on the other side and who, so the Players online count still covers everyone and shared data still crosses over. Older versions all stay in the first half: update every Void addon.
- **WoW Forever, fixed: kept out of the channel for the rest of the hour.** When the channel won't let you in, the addon now tries again every 5 minutes, and a /reload tries again straight away. The status line no longer says you were banned: the game only says "not allowed", and a full channel is the likely reason.

## 0.4.46 — 2026-12-23
- **WoW Forever, fixed: "Layer helpers" showed 0.** Since the 12-22 update the Players online box and the layer window only counted players heard from since you logged in. They now count the Void players on the shared channel (every one of them can help you hop), less those who turned Help others off.
- **WoW Forever: when the Void sharing channel won't let you in,** the addon asks Void players who are inside. If they are, it stops knocking for the rest of the hour (every try leaves a dead channel entry until you log out), keeps sharing with the players it has heard from, and tries the next hour's channel. The status line says the channel "keeps you out (it may be full, or you were banned)".
- Fewer hidden whispers to players who have logged off: Void players heard from in the last few minutes are asked first, and a player who turned out to be offline is left alone for an hour (was 30 minutes).

## 0.4.45 — 2026-12-22
- **WoW Forever, fixed: Void sharing stuck on "blocked".** Each Void addon also kept its own old channel, and channels the game refused stayed in your list, until every chat channel slot the game allows was full and no channel could be joined. Void addons now use one channel only, leave the old ones and clean up after themselves. Versions before this one only reach each other: update all your Void addons.
- The Void addons panel matches VoidBars 2.0.2 ("Bars & combat" with its parts listed under it).
- Per-character settings are saved for a character new to the addon too.

## 0.4.44 — 2026-12-20
- The Void window shows the server time and your local time on its start page.
- **WoW Forever, fixed: "You aren't in a party." after a layer hop, from other addons too.** When the hop's helper leaves, the game still counts you as "in a group" of one for a while, and any addon that talks to the party then (DBM does) got that line back in chat. While nobody else is in your group it is now hidden; in a real group it still shows.

## 0.4.43 — 2026-12-14
- **WoW Forever, fixed: a "blocked action" error from VoidNet during fights.** When the game turned you away from the Void sharing channel and the retry landed in a fight, the addon tried to leave the channel mid-combat, which the game blocks (BugSack showed `LeaveChannelByName`). It now waits until the fight is over, then rejoins.

## 0.4.42 — 2026-12-12
- **WoW Forever, fixed: a stray "You aren't in a party." in chat.** When a layer hop didn't go through (you accepted the helper's invite but the group never formed), VoidLayer still tried to leave the group as it moved on, and the game answered "You aren't in a party." at what looked like random moments. Now it only leaves a group you're really in. The fix reaches every Void addon you run.
- **WoW Forever, fixed: the players box could say "rejoining..." for minutes after you were back in.** When the game turns you away from the Void sharing channel for a moment (it does that after some loading screens), VoidNet tries again and gets back in, but the box only showed your numbers again at its next 5-minute check. Now it reads the channel as soon as you're back in, so the numbers return within seconds.

## 0.4.41 — 2026-12-09

- **WoW Forever, fixed: Void addons no longer take your low chat channel numbers.** The Void sharing channels used to be joined before the game's own, so General or Trade had a different number for you than for everyone else (ask a guildie "what number is General?" and yours didn't match). Now the Void channels are moved behind the game's channels and any you joined yourself, keeping their order, so /1, /2 and the rest match everyone else's. It happens by itself a few seconds after you log in, never in combat or in a battleground.

## 0.4.40 — 2026-12-08

- **WoW Forever, fixed: Void sharing no longer shows "blocked" after a loading screen.** Right after a loading screen (entering a dungeon, a battleground, a /reload) the game can turn you away from the sharing channel for a moment. VoidNet read that as a ban and used up every backup channel in seconds, so sharing stayed "blocked" for up to an hour. Now it tries the same channel again (after 20, 40 and 80 seconds) and only moves on if it keeps being refused; a real ban or a changed password still moves on at once. While it tries again, the Players online box says "rejoining..." instead of "blocked".

## 0.4.39 — 2026-12-07

- **WoW Forever: hijackers of the sharing channel are kept out, without hurting innocent players.** Only an act the game itself names (someone kicking or banning a player, or changing the channel password) can mark a player as a hijacker, and only after they were asked and never answered as a Void player over about half an hour; a Void player heard from in the last hour is never marked. Such a mark is shared with other Void players (it counts once 3 of them saw it), and a Void player who owns the channel bans marked hijackers from it. What is only suspected (someone handed moderator powers by hand, a refusal right after someone gained power) stays on your client: that player just isn't handed the channel.
- **WoW Forever, fixed: sharing no longer gets stuck on "blocked".** When VoidNet moved to a backup channel, it joined the new channel before the game had let go of the old one; the game refused that join, it was read as a ban, and every backup of the hour went in seconds: the players box said "blocked" until a /reload. It now leaves first and joins once the old channel is gone, and tries a refused join once more before it counts. When every backup refuses you (someone can take them over, since the names come from public code), it falls back to one of the hour's channels that still lets you in and stays there, instead of showing "blocked" for the rest of the hour; only if all four refuse you does it show "blocked", and it tries again every 5 minutes. A channel owner who doesn't answer now gets 5 checks a minute apart (was 3, 30 seconds apart) before everyone moves, so a Void player busy in a long boss fight isn't taken for a hijacker.

## 0.4.38 — 2026-12-05

- **VoidHub window, calendar pages (with VoidCalendar):** with "My time" on, events sit on their date in your time (a 12 AM raid showed a day late). The month view's "+N more" no longer hides under the third event. The Start page's next event shows its time, skips events that already started, and says "Running now" for holidays under way.

## 0.4.37 — 2026-12-03

- **VoidHub window:** VoidDungeon is listed as part of VoidMap now (it moved into VoidMap 0.4.0).
- **VoidHub window:** the PvP rank page marks your next rank on its bar; with VoidHonor installed, its voidscout.io sharing switches show there too; a new VoidLayer picture.

## 0.4.36 — 2026-11-30

- **VoidHub window (WoW Forever): no more redrawing over and over.** Its pages redraw only when something they're waiting for arrives. The Quest Book page used to redraw whenever any item loaded anywhere in the game (tooltips, the Auction House), and the gear upgrade pages could redraw every second with a short pause.

## 0.4.35 — 2026-11-29

- **VoidHub window, Start page:** the weather where you are, next to your zone, with an animated sky behind your name: rain, snow, a sandstorm, the sun by day, or the moon and stars on a clear night.
- **VoidHub window:** new pictures for VoidHonor (the battleground box with its capture timers) and VoidChat (the Trade board) on the pages of Void addons you don't have yet.

## 0.4.34 — 2026-11-26

- **Fixed: Void players losing each other every hour (WoW Forever).** On the hour, every player's addon checked the new hour's shared channel at once. With 200+ players the channel's owner couldn't answer them all in time, so most addons gave up on it and moved to backup channels: within minutes everyone was spread over 4 channels, sharing only with a slice of the others, and the players box dropped (230 to 65 on the Alliance side). Now a few players check right away and the rest later, spread out, so everyone stays together. A channel taken over by someone else is still left within minutes. Also: the players box shows the right count a minute after the hour instead of five, and a channel's owner is no longer missed in channels of 300+ players.

## 0.4.33 — 2026-11-25

- **VoidHub window (WoW Forever):** right-click the VoidHub minimap button (or type /vhub) for every Void addon in one window: quests, layers, gear, gold, professions, combat, dungeons and more, each drawn from its own addon, with a Start page for what to do right now. Addons you don't have show a screenshot and how to get them. Shift + right-click opens Copy settings from another character. It comes inside every Void addon: nothing extra to install.

## 0.4.32 — 2026-11-25

- **Lighter on your computer.** Minimap nodes are drawn once and only move when you move, turn or zoom (no more redrawing every second), and nodes shared by other players are added once a minute.

## 0.4.31 — 2026-11-24

- **Layers work again after the game's November 20 update (WoW Forever).** The update gave every NPC a number of its own, so the layer read off the NPCs around you kept jumping. The layer engine every Void addon shares (from VoidLayer 0.6.0) now names your layer itself and lets the game keep the name right: a world refresh or a hop gives you a new name, Void players who turn out to be on one layer take one name, and a layer hop turns down an invite from a helper who's on your layer already.

## 0.4.30 — 2026-11-21

- **Fixed on WoW Forever: earnings without prices.** The game stopped telling addons your realm's name, so the earnings window found no VoidAH prices and your per-character settings weren't loaded. Both work again, from where they were saved before.

## 0.4.29 — 2026-11-21

- **Minimap HUD keeps Questie's icons.** With the HUD on, Questie's quest icons stay on the minimap where they belong.

## 0.4.28 — 2026-11-20

- **More gathering spots (WoW Forever).** 31 more herb and ore spots shared by players (1,147 in all), the first in Azshara among them.
- **English names only.** A spot shared by a player whose game is in another language is used only with its English name, so a herb never shows up under a foreign name.

## 0.4.27 — 2026-11-20

- **More gathering spots (WoW Forever).** Updated with the herb and ore spots VoidGather players shared, now from both factions.

## 0.4.26 — 2026-11-18

- **A bigger starter map on WoW Forever:** 962 gathering spots in 19 zones (was 90 in 5), from Void players' own gathering, each spot confirmed by 2+ players.
- `/vg net` says what other players' spots brought: new to you, backing a spot that isn't settled yet, or already known; and how many questions you answered (or had nothing to answer with).

## 0.4.25 — 2026-11-17

- **Layer helping finds players faster (WoW Forever).** A layer question now reaches the Void players it asks in about a second instead of eleven, so Refresh and hops see the other layers right away. Same message rate over time, well under the game's limit.

## 0.4.24 — 2026-11-17

- **VoidNet: one hidden channel for every Void addon (WoW Forever).** VoidLayer, VoidSweep, VoidQuest, VoidGather, VoidBounty and VoidDungeon now share ONE channel instead of one each. The Void players box shows **VoidNet** (every Void addon player online, each counted once) with **Layer helpers** under it. Players on an older version are still reached through the old channel, which goes away 30 days after the last of them updates.
- **Harder to grief:** the channel name changes every hour, with backups. If someone takes the channel over, bans or kicks Void players, or changes its password, every Void addon moves to the backup and ignores that player for 24 hours (a report from others counts only when 3 different Void players saw it). Nothing is shown as a list of names.
- **You can now help other players change layer** (WoW Forever): when a Void player on your layer asks, you send them a quick group invite, only while you're solo and out of combat. A short pop-up says so once. Don't want it? Turn it off with the hub's **Help Void layer hopping** switch (the same switch for every Void addon).

## 0.4.23 — 2026-11-14

- **WoW Forever layers:** a picked node is tied to your layer by the layer's real number now (tested with two players side by side: the old number was different for every player), and a companion pet can't flip your layer any more.

## 0.4.22 — 2026-11-14

- **Fixed (WoW Forever): after the game's world refresh moved you to another layer,** VoidGather kept using the old one for up to 3 minutes, so picked nodes could be counted on the wrong layer. It now reads your new layer straight away.

## 0.4.21 — 2026-11-12

- **Fixed: a side of a box could be missing**, e.g. the right line of the recipes box and its buttons when the game window is an odd number of pixels wide. Every Void box now always shows all four border lines.

## 0.4.20 — 2026-11-12

- **The players-here box:** its tooltip no longer covers the box while you drag it, and it opens above or below the box depending on where the box sits on screen.
- **Void hub button:** left-click opens one panel with all your Void addons by name, grouped, each with its own on/off switches (it replaces the ring of icons), with a background slider. The hub's info window now stays where you put it.

## 0.4.19

- **One node, one spot.** A herb or ore dot you hover is read to about 10 yards, and the cursor drifts a little on it, so one node could be saved (and shared) as 3 or 4 spots. A hovered node now merges with your spot of it within 25 yards, and gathering it later moves that spot to where you stood.
- **Zone catch-up retries.** When you log in, the list of other players can still be loading; asking for the zone's spots now tries again a few times instead of waiting for your next zone change.

## 0.4.18

- **WoW Forever: sharing per faction.** The sharing channel listed both factions, but whispers don't cross factions, so every message to the other side bounced and the players box counted people you couldn't reach. Horde and Alliance now each have their own channel. `/vg net` shows how many whispers bounced. Older versions stay on the old channel: please update.

## 0.4.17

- **Point at a dot, save the node.** Hover a herb or ore dot on your minimap (Find Herbs / Find Minerals) and VoidGather saves that node right where the dot is, without you gathering it, and shares it like your other new spots. Its tooltip says "You saw a node here on the minimap"; gather there later and it becomes a normal spot. Only names VoidGather knows as herbs and ores are saved.

## 0.4.16

- **WoW Forever:** Herbalism and Mining skill now read correctly there: node skill colours, the Settings skill rows and `/vg best` work (it says when you're at a rank cap). Crafting goals and the lumber option are hidden there.

## 0.4.15

- **Nothing about other players is saved any more:** the short list of players who had just logged off (it kept the online count right after a reload) now lasts only for your session, and the old saved list is deleted.

## 0.4.14

- **Fixed: box borders missing a side.** Depending on where a window sat on screen, its left, right or bottom line could vanish. Borders are now exactly one screen pixel and can't round away.

## 0.4.13

- **Nodes you just picked fade on the map and minimap** until they should be back, and their tooltip says "Picked 4 min ago · back in about 11 min". VoidGather learns how long each kind (herbs, ore, lumber) takes to come back from your own gathering; until it has seen that a few times it guesses 15 minutes. Skinning isn't tracked.
- **WoW Forever: per layer.** A node is only gone on the layer you picked it on. VoidGather works out your layer from the NPCs around you, and a node you picked on another layer shows normally with "it may be up on yours", so after a layer change the nodes are fresh again.
- All of it stays on your PC; nothing extra is sent.

## 0.4.12

- **WoW Forever: sharing moved to a new password-protected channel, a fresh one every day.** The old channel was open: anyone could join it by hand, become its owner and ban players, which silently stops their sharing (it happened to VoidQuest's channel). Now every VoidGather player joins that day's channel with its password, and at 00:00 UTC everyone moves to the next one together, so even if someone gets in, it only lasts until the next day. Players on older versions aren't counted until they update. Retail is unchanged.
- **"blocked" in the players box** when the game won't let you into the sharing channel, and `/vg net` says why.

## 0.4.11

- **Quick switch: World map spots.** In the Void hub's Quick switches box (left-click the hub, or `/vquick`), hide or show VoidGather's spots on the world map when it gets crowded. The minimap keeps its own.

## 0.4.10

- **Quick switch for the gathering HUD:** left-click the Void hub button by your minimap and a Quick switches box opens next to the addon icons, with Gathering HUD on/off (also `/vquick`).

## 0.4.9

- **Minimap pins never cover the game's herb and ore dots.** While Find Herbs or Find Minerals is on, VoidGather marks those spots with four small ticks around them (in the skill-up color), so the yellow dot of a live node shows in the middle, and hovering it shows the game's tooltip again.
- **Gathering HUD: hold Shift to see what a dot is.** The HUD stays click-through while you play; holding Shift over it lets you hover the game's dots for their names.

## 0.4.8

- **Choose how often auto-switch flips Find Minerals / Find Herbs:** every 3, 5, 8 or 10 seconds, right under the Auto-switch box in the settings window. The default is now 5 seconds (was 3).

## 0.4.7

- **WoW Forever: the players box is right after a /reload.** Players who logged off stay on the sharing channel's list; VoidGather already left them out once a message to them bounced, but forgot that on every reload, so the count jumped up (5 instead of 2) for a minute. It now remembers.

## 0.4.6

- **Known spots come with VoidGather.** A new character no longer starts with an empty map: VoidGather now ships with the spots its players have gathered so far (WoW Forever: Durotar, The Barrens, Tirisfal Glades, Silverpine Forest and Stonetalon Mountains; retail: Midnight zones). They show faded like shared spots, with "comes with VoidGather" on hover, and become yours once you gather there. Only spots gathered by hand or confirmed by two players are included. This matters most where few players of your faction use VoidGather, because sharing never crosses factions.
- **Lighter sharing.** Spots everyone already has from VoidGather itself aren't sent again.

## 0.4.5

- **WoW Forever: the players box shows the right count.** VoidGather, VoidQuest and VoidSweep each read their own sharing channel's member list, but the game hands out only one list at a time, so they took it from each other. A count could stick, and VoidGather could lose its list of players to ask for spots. They now take turns.
- **Offline players stay off the count.** A player who logged off stays at 0 until a message to them goes through again. Before, they came back as "online" every 30 minutes.

## 0.4.4

- **Fixed: sharing errors during encounters.** While the game's chat lockdown is on (boss fights), system messages are hidden from addons; VoidGather read one and errored. It now skips them, and joining the sharing channel waits until combat or the lockdown is over, then tries again.

## 0.4.3

- **WoW Forever: offline players no longer counted or messaged.** Forever's sharing channel still lists players who have logged off. When one of them can't be reached, VoidGather now leaves them out for 30 minutes, so the players box shows who's really online and spots go to players who can get them.
- **The players box says "Players online" on WoW Forever** (it counts players online, not per zone, there), and it has room for VoidQuest's line too.

## 0.4.2

- **Spot sharing works again on WoW Forever.** Forever's live servers stopped carrying addon messages on the hidden sharing channel, so shared spots silently stopped arriving there. On Forever, VoidGather now sends them by hidden addon whisper to a few other VoidGather players online instead (they never show in chat). Retail is unchanged.
- **On Forever the players box counts VoidGather players online** (Forever can't count them by zone any more). `/vg here` says the same.
- **Auto-tracking no longer errors in battlegrounds** (your speed is hidden there), and stays off in instances, where there's nothing to gather.

## 0.4.1

- **Deposit for crafters covers everything your crafters use.** With VoidBags, the warband bank's "Materials for your crafters" list now has every material in your bags that one of your other characters' professions crafts with (dust and crystals for your enchanter, herbs your scribe mills, cooking ingredients for your cook), not only crafting goals. Goals still come first with their exact counts. What the character you're on crafts with stays in its bags, except disenchanting materials (dust, shards, Dawn Crystals), which always go to the warband bank for your enchanter. A character's professions count once it has logged in with VoidBags or opened its profession window.
- **Take my materials** (with VoidBags): the reverse, what in the warband bank the character you're on crafts with, back into its bags. A character with Enchanting takes the disenchanting materials too.
- **Only crafting materials move**, never potions, food or gear a recipe happens to take. A profession a character has never leveled (Cooking 1/100) doesn't count as one it crafts with.

## 0.4.0

- **Crafting goals in every profession.** The **Set a crafting goal** button (it was "Set a gather goal") now shows on every Midnight recipe, not just the ones made straight from herbs, ore, leather or cooking ingredients: Inscription's inks and Treatises, Enchanting's enchants, Jewelcrafting, Tailoring and Engineering recipes, crafted gear. Hovering an ink, dust or other crafted material shows which of your characters crafts with it.
- **Your characters' materials in VoidAH.** VoidAH's profession leveling plan uses VoidGather's count of every character's bags and bank, so it can use what your alts hold before telling you to buy.

## 0.3.5

- **Settings are per character.** Each character keeps its own VoidGather settings, and a new character starts with the settings of the one you played last, so nothing resets when you update. Right-click the Void hub icon by your minimap and pick **Copy settings from...** to take another character's settings for one Void addon or all of them. Window positions, your spots, earnings, recipes and crafting goals stay shared by all your characters.

## 0.3.4

- **Gathering for your other characters.** Open a profession window once on each character and VoidGather remembers its recipes. Hovering a herb or ore on any character then shows who of yours crafts what from it.
- **Crafting goals.** Click **Set a gather goal** in a recipe's profession window (or **Add a goal** in the settings window) and pick how many to craft. The earnings box lists the materials still missing on every character, the ones you gather first ("Azeroot 9/15"), says when everything's in, and counts the goal down as you craft. Counts include your bank, the warband bank and what your other characters held the last time you played them (right away with VoidBags).
- **Deposit for your crafters (with VoidBags).** At the bank, VoidBags' Warband tab lists the goal materials you're carrying that your crafter still needs, with one button to put them in the warband bank.

## 0.3.3

- **Compass on the HUD.** N, E, S and W sit on the HUD's rim and turn as you turn, with north in cyan and your heading (N, NE, E...) just above the ring, so you always know which way you're flying.
- **Void hub icons in rings.** Clicking the Void hub icon fans your Void addons out in rings around it (5, then 7, 9, 12), opening away from the minimap instead of one long column.

## 0.3.2

- **Gathering HUD.** Your minimap, big and see-through in front of you and turning with you: the game's own herb and ore dots (Find Herbs / Find Minerals) float around you, with VoidGather's spots (and VoidSweep's, if you have it) on top. Its buttons wait in a dark circle where the minimap normally sits, and turning it off puts everything back, zoom and rotation included. Set a key in Keybindings > AddOns > VoidGather, use `/vg hud`, or tick it in the settings window (size, how much of the map shows underneath, Move HUD to place it). It switches outside combat.
- **Void hub pop-up** opens next to the hub icon again when another addon moves or fades the minimap (a gathering HUD did both).

## 0.3.1

- **Players-here box.** A small box you can drag anywhere showing how many other VoidGather (and VoidSweep) players are in your zone, kept up to date as people come and go. Tick it in the settings window or use `/vg box`.

## 0.3.0

- **What your gathering is worth.** Herbs, ore, skins, lumber and fish are priced as they land in your bags (VoidAH, Auctionator or TSM if you have one, else the vendor price). Tick **Earnings box on screen** in the settings window, or `/vg earn`, for a small box you can drag anywhere: session total and gold per hour, with the split by profession and your best items on hover. Only time spent gathering counts toward the hourly rate.
- **Sell it or craft it?** Hover a herb, ore, leather or cooking ingredient to see its sell price and what each piece is worth crafted (potion, flask, mulch, ingot, armor kit, food), best three first, with "you can make it" when you know the recipe. The earnings box shows the crafted value of your loot in green and what the session would be worth crafted. Built from every Midnight recipe in the game's data and your own auction prices.
- **Best zones.** Each zone keeps a gold-per-hour record across sessions: `/vg earn zones`. `/vg earn history` lists recent sessions. A session ends 15 minutes after your last loot or with `/vg reset`, and carries over a /reload.
- **A real settings window.** The Void hub icon, the world map button and `/vg options` open a proper VoidGather window in the Void addons' style (drag the title bar, x or Esc to close) instead of a dropdown menu. The hub icon is new: VoidGather now shows up in it, and right-clicking it turns the earnings box on or off.
- **Waypoints across continents.** A pin in another zone or continent now sends you to the right portal first, then on to the spot after you arrive.

## 0.2.2

- **Smaller, see-through minimap pins.** The squares on your minimap were big enough to hide the terrain. They are now smaller and 70% opaque, with a thinner skill-color edge. The world map button has two new settings, **Minimap pin size** (Small / Medium / Large) and **Minimap pin opacity** (50% / 70% / 100%), and a pick shows on the minimap at once.

## 0.2.1

- **Who's here.** When you enter a zone, VoidGather tells you how many other VoidGather players are in it. It stays quiet when nobody else is there; `/vg here` asks anytime. Caves and city floors count as their zone, instances aren't counted, players with sharing turned off aren't counted, and players on an older VoidGather don't answer yet.

## 0.2.0

- **Skill-up colors.** Herb and ore pins get an outline in the profession window's colors: orange always gives a skill point, yellow usually, green rarely, grey never (grey pins fade). It reads your Midnight Herbalism and Mining skill and each node's skill thresholds from the game's own data, and turns off once you're maxed.
- **Where to go.** The world-map menu shows your skill, which nodes give points now, and a **Go:** button that sets a waypoint to the best known spot. `/vg best` does the same from chat.
- **"Only nodes that give skill"** in the map menu hides the grey ones.
- **Midnight ore is saved again.** Midnight's mining cast has its own name ("Midnight Mining"), so ore you mined there was never saved. Herbs were fine.
- Sharing sends its messages at a steady pace instead of in bursts. Spots named from your loot merge with the same node shared by others. Leaving a map in combat no longer leaves its pins over the next one, and the waypoint watcher stops when the waypoint isn't VoidGather's.

## 0.1.5

- **`/vg net` shows who else is out there.** Besides checking that sharing works, it now tells you how many other VoidGather players are online on your realm group right now, and how many messages you've received from other players this session.

## 0.1.4

- **Smooth minimap pins.** Gathering pins no longer jitter while you fly or ride; they now move with the minimap every frame.

## 0.1.3

- **Minimap pins now actually show.** A bug kept every gathering spot off the minimap (the world map was fine).

## 0.1.2

- World map pins are now small colored diamonds (blue mining, green herbs, white skinning, teal lumber) drawn underneath quest markers, flight points and entrances, so they no longer cover what you're questing on.
- New: "Only my professions" (on by default) hides spots for professions you don't have. Lumber always shows.
- New: "World map dots" switch in the map menu, to keep pins on the minimap only.
- Updated for WoW 12.1.5 — no longer shows as out of date.

## 0.1.1

- Fixed: the world-map button could sit on top of another addon's map button and hide it.
- The map button's gold ring is now centered, with a round icon.

## 0.1.0 — first release

- Saves every mining, herb, skinning and lumber spot you gather to your world map and minimap.
- Shares spots with other VoidGather players on your realm (live, plus catch-up when you enter a zone). `/vg share` turns it off.
- Click a pin for a waypoint.
- Session loot tally (`/vg stats`).
- Optional auto-switch of Find Minerals / Find Herbs (`/vg track`).
- World-map button with filters and options.
- Works in WoW Forever and WoW 12.1.
