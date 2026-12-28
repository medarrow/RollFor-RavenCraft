# RollFor for RavenCraft

RollFor manages rolling for items: soft-res, main-spec, off-spec and transmog rolls, raid-rolls and master loot.
This version is for the [RavenCraft](https://ravencraft.io/) 1.12.1 client and works with ClassicAPI.

It's a fork of [prodigeomix/RollFor](https://github.com/prodigeomix/RollFor) 4.8.2, with a few fixes. Nearly all of
the work here was done by the authors in the credits below.

## Credits

- [obszczymucha](https://github.com/obszczymucha) wrote the original addon:
  [obszczymucha/roll-for-vanilla](https://github.com/obszczymucha/roll-for-vanilla)
- [sica42](https://github.com/sica42) added the options window, winners list, quick award, roll popup for raiders and
  more: [sica42/RollFor](https://github.com/sica42/RollFor)
- [prodigeomix](https://github.com/prodigeomix) made the 4.8.2 version this is based on:
  [prodigeomix/RollFor](https://github.com/prodigeomix/RollFor)
- [Salahaja](https://github.com/Salahaja) worked out the ClassicAPI minimap button fix:
  [Salahaja/RollFor](https://github.com/Salahaja/RollFor)

## What's different here

- **Auto master loot, auto group loot and the master loot warning** now recognize the bosses in Upper Karazhan and
  Timbermaw Hold, and Ezzel Darkbrewer in Blackwing Lair. The Lower Karazhan bosses were listed under the wrong zone.
  Sapphiron and Kel'Thuzad are also listed under The Upper Necropolis.
- **"Assign self" button:** master looters get a button that assigns the item to themselves. It asks first. In the options,
  under Looting, you can hide it, or let Shift-click skip the question, even for Bind on Pickup items.
- **Quick award to self** (Shift-click the "..." button) is gone, because "Assign self" replaces it. If you aren't eligible
  for an item, "Assign self" tells you in chat.
- **Drop announcements** work for every mob, also when several have the same name.
- **Bodies that AutoAreaLoot opens** (1.5.0 or newer) are announced under their own name, whatever you are targeting.
- **AutoAreaLoot's "money only" option** also applies to RollFor's auto-loot, so it takes only coins.
- **Auto-loot coins with SuperWoW** stays off when you turn it off. It used to turn back on at every login.
- **Minimap button:** with ClassicAPI, one click opened and closed the window. Now it counts once. Right-click opens the
  options, and locking the button takes effect right away.
- `/rf options` opens the options window, like `/rfo`.

The version is `4.8.2-RavenCraft-f`. Only the letter goes up with our updates, so RollFor doesn't tell raiders on 4.8.2 that they need to update.

## Install

1. Download `RollFor.zip` from the [latest release](https://github.com/medarrow/RollFor-RavenCraft/releases/latest).
2. Delete the old `Interface\AddOns\RollFor` folder. Your settings are in the `WTF` folder and are kept.
3. Extract the ZIP into `Interface\AddOns`.

The folder must be named `RollFor`, or the addon won't load. The "Source code" downloads and the green **Code** button
use a different folder name, so rename the folder if you use those.

---

The rest of this page is from the versions this one is based on.

## Changes in earlier versions
### v4.8.2 Improvements & Bugfixes
* **Raidres SR+ Standard (v3.2) Full Support**:
  * Added full compatibility with the Raidres SR+ v3.2 specification.
  * Properly parses duplicate reservations for the same item by retaining the highest points (`math.max`), preventing point overwrites and desynchronization.
* **Auto Master Loot & Auto Group Loot Stability**:
  * **Fixed Loot Window Autoclose**: In Vanilla 1.12.1, calling `SetLootMethod("group")` while the corpse loot window was open caused the server to forcefully abort active looting sessions. Switching to group loot is now safely deferred until all active looting and rolling sessions conclude.
  * **Removed Combat Tracker Desyncs**: Stripped unstable combat-drop listeners that caused erratic loot mode flips during raid wipes, Feign Death, or Vanish.
* **Auto-Loot Protection for Soft-Reserved Items**:
  * When Auto-Looting below Epic threshold is active, soft-reserved Rare (Blue) BoE/BoP items are strictly protected and will never be automatically scooped into the Master Looter's personal bags.
* **Boss Catalog & Orthography Updates**:
  * Fixed typo for `"Bloodlord Mandokir"` in Zul'Gurub.
  * Added alias for `"Brood Commander Axelus"` in Ruins of Ahn'Qiraj (AQ20).
  * Added missing `"Temple of Ahn'Qiraj"` (AQ40) zone table.
  * Pruned non-boss trash mobs (*Witherbark Speaker*, *Vilebranch Speaker*) from the boss database.
* **Vanilla 1.12.1 Engine Resilience**:
  * Defensively guarded post-1.12 FrameXML C-APIs (`SetJustifyV`, `SetAutoFocus`, `SetMultiLine`, `HookScript`) to guarantee 100% crash immunity on pure 1.12.1 and Turtle WoW clients.
  * Eliminated invisible mousetrap frame click-interceptions during UI fade-in.

### Earlier Fork Features
This version also includes the following features:
* New option `/rf config auto-class-announce` Toggle replace normal roll message with classes for items that has class restrictions.
* New option `/rf config auto-tmog` Toggle automatically disable tmog roll option on trash loot.
* New option `/rf config loot-frame-cursor` Toggle loot frame being positioned at cursor location.
* New popup to keep track of winners. Shift-click map icon or type `/rfw` to access.
   * Right click headers to customize filters
   * Click headers to sort the list
   * Right click roll type to change it.
* Tracks raid trades
* New options GUI. Ctrl-click map icon or type `/rfo` to access.
* Show roll popup for all group/raid members who have the addon installed when loot master starts a roll.
   * Enable with `/rf config client show-roll Eligible` or `Always`
   * `/rf config client` to view additional client options

## Demo

### NEW

**Classic Look**

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/classic-look.png?v=2)">

Enable: `/rf config classic-look`

See the classic-look in action: https://youtu.be/G37j5XXBKxs


### Overview

In this example, the addon shows the soft-ressed items in the loot list.  
The Master Looter raid-rolls the trash item, then rolls non-SR items.  
Then the SR items are rolled.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/bindings.gif?v=2" alt="overview" style="width:1350px;height:350">

View better quality (fullscreen): https://youtu.be/f5nY-CxreIM


### Tie roll

In this example, the addon automatically detects that the item is soft-reserved by two players.  
It restricts rolling for the item to these players only and resolves any tie automatically.  
The Master Looter then assigns the item directly to the winner.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/gui-sr-tie.gif" alt="soft-res rolling" style="width:1024;height:380">


### Two top rolls win

In this example, two identical items drop. When clicked on any of these, the addon selects  
both and performs a "two-top-rolls-win" roll.  Then the Master Looter is presented with  
individual award buttons for each winner.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/two-items.gif" alt="two top rolls win" style="width:1100px;height:306">


## Features

### Fully SR-integrated loot list
<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/loot-list.gif" alt="SR-integrated loot list" style="width:720px;height:350">

---

### Automatically enables Master Loot when a boss is targeted
Disable this feature with:  
```
/rf config auto-master-loot
```

---

### Shows the loot that dropped (and who soft reserved)
<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/dropped-loot.gif" alt="Shows dropped loot" style="width:720px;height:350">

---

### Makes Master Loot window pretty and safe
* one window with players sorted by class
* adds confirmation window

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/master-loot-window.gif" alt="Pretty Master Loot window" style="width:720px;height:350">

---

### Fully automated
 * Detects if someone rolls too many times and ignores extra rolls.
 * If multiple players roll the same number, it automatically shows it and
   waits for these players to re-roll.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/tie-winners.gif" alt="Tie winners" style="width:720px;height:350">

---

### Soft res integration
 * Integrates with https://raidres.fly.dev (1.12.1).
 * Integrates with https://softres.it (2.5.2) via Gargul Export.
 * Minimap icon shows soft res status and who did not soft res.
 * Fully automated (shows who soft ressed, only accepts rolls from players who SR).

---

### And more
 * Supports "**two top rolls win**" rolling.
 * Supports **raid rolls**.
 * Supports offspec rolls (`/roll 99`).
 * Supports transmog rolls (`/roll 98`) (1.12.1).
 * Automatically resolves tied rolls.
 * Highly customizable - see `/rf config` and `/rf config help`.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raid-roll.gif" alt="Raid roll" style="width:720px;height:350">

---

### See it in action
https://youtu.be/vZdafun0nYo


## Usage

### Roll item
```
/rf <item link>
```

---

### Raid-roll item from your bags
```
/rr <item link>
```

---

### Insta Raid-roll item from your bags
```
/irr <item link>
```

---

### Roll for 2 items (two top rolls win)
```
/rf 2x<item link>
```

---


### Ignore SR and allow everyone to roll
If the item is SRed, the addon will only watch rolls for players who SRed.
However, if you want everyone to roll, even if the item is SRed, use `/arf`
instead of `/rf`. "arf" stands for "All Roll For".

---


## Soft-Res setup

1. Create a Soft Res list at https://raidres.fly.dev (1.12.1) or https://softres.it (2.5.2).  
2. Ask raiders to add their items.
3. When ready, lock the raid and click on **RollFor export** (raidres.fly.dev) or **Gargul Export** (softes.it) button.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raidres-export.jpg" alt="Raidres export" style="width:720px;height:350">

4. Click on **Copy RollFor data to clipboard** buton.

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/raidres-copy-to-clipboard.jpg" alt="Raidres copy to clipboard" style="width:720px;height:350">

5. Click on the minimap icon or type `/sr`.  
6. Paste the data into the window.  
7. Click **Import!**.  

<img src="https://github.com/sica42/roll-for-vanilla/blob/master/docs/softres-import.jpg" alt="softres-import" style="width:720px;height:350">

The addon will tell you the status of SR import.  
Hovering over the minimap icon will tell you who did not soft-res.  

The minimap icon will be **green** if everyone in the group is soft-ressing.  
The minimap icon will be **orange** if someone has not soft-ressed.  
The minimap icon will be **red** if you have an outdated soft-res data.  
The minimap icon will be **white** if there is no soft-res data.  

To show the SR items type:
```
/srs
```

If someone needs to update their items, repeat the process and copy the data again.


### Soft-Res data format

The SR data from *Raidres* is a **Base64** encoded **JSON**. Decode it to see what's inside.  

---


### Fixing mistyped player names in SR setup

When using soft-res, the players sometimes mistype their nickname, e.g. 
`Johnny` in game will be `Jonnhy` in the raidres.fly.dev website.  
The addon is smart enough to fix simple typos like that for you.  
It will also deal with special characters in player names.  
However, sometimes there's so many typos and the addon can't match the  
player's name - you have to fix it manually.  

`/sro` (stands for SR Override) is the command to do this.  

---


### Finish rolls early
```
/fr
```

---


### Cancel rolls
```
/cr
```

---


### Show soft-ressed items
```
/srs
```

---


### Check soft-res status (to see if everyone is soft-ressing)
```
/src
```

---


### Clear soft-res data
Click on the minimap icon and click **Clear** or type:  
```
/sr init
```

---


## Shoutouts

Thank you to:
  * **Turtle WoW devs** for amazing content. You cunts should switch to a better client.  
  * **Itamedruids** for *Raidres* and adding the export function. Love your work.  
  * My fellow raiders (there's too many to mention).  
  * All bug reporters, testers and feature suggesters.  


## Need more help?

The best way to contact me is to message me on Discord.  
Username: **Obszczymucha**  

My character **Jogobobek** will no longer be available on Turtle WoW.  
I'm switching to Netherwing 3.0, perhaps under a different name :P  

Thanks Turtle for fun.

