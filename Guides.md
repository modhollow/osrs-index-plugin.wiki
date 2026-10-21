# Guides

The panel's **Guides** tab shows osrsindex.com's step-by-step guides inside RuneLite, the way Quest Helper shows a
quest: the Beginner walkthrough, quest orders, training and more, as the site offers them. You follow a guide one
step at a time, and quest steps go to the Quest Helper plugin.

![The Guides tab with a step open](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-guide-step.png)

- [Opening a guide](#opening-a-guide)
- [What it downloads, and when](#what-it-downloads-and-when)
- [A step](#a-step)
- [Your progress](#your-progress)
- [On the game screen](#on-the-game-screen)
- [Quest steps and Quest Helper](#quest-steps-and-quest-helper)
- [When a guide does not show](#when-a-guide-does-not-show)

## Opening a guide

1. Open the **OSRS Index** panel and click the **Guides** tab.
2. Click a guide. It opens at your current step: the first step you have neither done nor skipped.
3. **All guides** goes back to the list. The guide you opened stays the one you follow, with its map point, until
   you open another.

Guides need no link and no osrsindex.com account. Your progress needs you to be logged in to the game, because it
is kept per character.

## What it downloads, and when

Guides are public pages on osrsindex.com, so the plugin downloads them without your link token, linked or not.

| Request | When |
|---|---|
| `GET https://osrsindex.com/api/v1/guides`, the list | When you open the Guides tab, or the panel with that tab showing. At most once an hour. |
| `GET https://osrsindex.com/api/v1/guides/<id>`, one guide | When you open that guide, and again only when the site has changed it. |

Each request carries the plugin's version, and your IP address reaches the site as with any web page. Nothing about
your character goes with it. Nothing is downloaded on a timer: after a restart, the guide you follow comes back when
you next open the tab. See [[Connections it makes|Connections-it-makes]].

## A step

At the top of an open guide are its count, such as "5/43", and a strip with one segment per step: green done, orange
the current step, grey still to do, hatched skipped. Under the strip are your current step's section and number
("Lumbridge", "step 3 of 43").

Below, every step sits on a **route line**, with sections as diamonds on it. The node on the line says where a step
stands:

| Node | Meaning |
|---|---|
| A green disc with a tick | Done. The line below it is green. |
| An orange disc with a glow, title in orange | The current step. It is open. |
| A grey ring | Still to do. |
| A grey ring with a dash, title struck through, dashed line | Skipped. |
| A hollow green ring with a tick, title dimmed | Counted as done: you are past it (see [Your progress](#your-progress)). |
| An amber ring with **!**, "not done" after the title | Behind you: a later step is done, but this one is not. |

At the end of a row are badges: the quest icon on a quest step, a bag for the items to bring (green when you carry
them all, orange when some are in your bank, red when one is missing, grey when the plugin cannot tell), and a pin
when the step has a map point. Hover a badge for what it means. Click a section's name to fold it, and any step to
open it.

An open step is a card beside the line. It can show:

- tags: **OPTIONAL**, **SOLO**, and **RISKY** in red for a step where you can die;
- a **DONE** or **SKIPPED** note on a marked step, **COUNTED AS DONE** or **NOT DONE YET** on a step before your place,
  and a **QUEST HELPER** note on a quest step;
- its text, then what to do, numbered;
- an **IRONMAN** note with what an Ironman does instead, when you play one, and a **TIP** note;
- **BRING:** one line per item: its game sprite, its name, and a tag at the end saying where it is: **INVENTORY**
  in green when you carry it (worn counts), **BANK** in orange when it is in your bank, **DON'T HAVE** in red when
  you have neither. **CHECK BANK** means it is not on you and you have not opened your bank since logging in.
  **CAN'T CHECK** means the plugin has no item id for it: the site gave none, and the name is not one of the
  game's tradeable items, which the plugin looks up by name to fill the gap. The heading counts how many are in your
  inventory;
- **PICK UP ON THE WAY:** items to collect, with the same tags (**TO GET** when you have none yet), where from, and
  what for;
- **WHERE:** each place with a pin, filled when it has a map point and hollow when it does not, and how to travel;
- **NEEDS:** skills, quests, quest points, account type and anything else the site checks in the game (progress in a
  diary or minigame, items to have) as chips, with a green dot when you meet it, orange when a boost gets you there
  (within 5 levels of a boostable skill), red when you do not, and grey when the plugin cannot tell;
- **REWARDS**.

Its buttons:

| Button | What it does |
|---|---|
| **Mark done** | On the current step, a large green button. Marks it done, and the guide moves to the next step. |
| **Done**, **Skip** | Mark a step. A skipped step is left out of the count. |
| **Reopen** | Takes the mark off a step you marked. |
| **Not done** | On a step counted as done: you have not done it, so it stays behind you until you do. |
| **Start here** | On a step after your place: you start from it, so every step before it is behind you. |
| **Walk there** | Hands the step's place to the Shortest Path plugin, as [[Walk here from the site\|Walk-here-from-the-site]] does. |
| **Follow with Quest Helper** | On a quest step: see [below](#quest-steps-and-quest-helper). |
| **Open on osrsindex.com** | Opens the step's page on the site in your browser. |

## Your progress

- **Kept on your computer,** in your RuneLite profile, per character and per guide. It is not sent anywhere.
- **The plugin finds your place.** It reads your character (quests finished, levels reached, items you own) and
  goes through the guide section by section. The first section where less than four in five of the steps it can check
  are done is where you are, and your place is the last done step before the first one there you have not done. A
  quest you did early, far ahead of the guide, does not move it. A step before your place with nothing in the game to
  show it either way, such as "Make the account an ironman" or a walk between towns, is **counted as done**: you are
  past it. A step before it that the game shows is not done, such as a quest you started and never finished, is
  **behind you**: flagged, listed under the strip ("2 earlier steps are not done: show"), and not made your current
  step. Your current step is the first open one after your place. A new character, with nothing done, starts at step
  one.
- **Your bank counts too.** A step that picks items up for later quests is done once those quests are finished, and a
  step that gives an item that cannot be traded is done once you own it, carried or in your bank. The plugin keeps
  the bank as you last saw it, so this works before you open your bank in a session.
- **If you followed the guide by hand** past what the game can show, open the step you are on and press **Start
  here**: every step before it is then behind you. A step counted as done that you have not done takes **Not done**.
- **The count** reads like "5/43", over a strip that fills as you go: done and counted-as-done steps out of every step
  you have not skipped. The site counts only the steps you ticked or that tick themselves, so its count for the same
  character can be lower.
- **Steps tick themselves.** A step the site says is complete once you reach something, such as a level, a finished
  quest, a stage of a diary or minigame, or items held, is marked done when your character gets there. One the site
  says is complete when something happens (reaching a place, talking to someone, a kill) is marked done when it does. A quest step is done when its quests are finished.
  For the current step, the plugin also watches for what its title asks: talking to the person it names ("Meet the
  Mining Instructor"), killing what it names ("Kill a goblin", "Kill 5 cows"), reaching the place it sends you to
  ("Go to Draynor Village", within 6 tiles), or carrying every item it says to get ("Buy a hammer"). The guide then
  moves to the next step by itself. All of this is read in your client and sent nowhere. A step none of these fit is
  ticked with **Mark done**.
- **When a guide changes on the site,** your marks stay. A step the guide no longer has is left out of the count.

## On the game screen

As Quest Helper does, the plugin shows the current step in the game itself:

![The step box](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/step-box.png)

- **The step box**, at the top left: the guide and its count, the current step, its text (the Ironman text for an
  Ironman), where it is, and each item to bring that you are not carrying, in red.
- **The tile:** the step's tile is outlined in the game world once it is in view.
- **The minimap arrow** points the way from the minimap's edge, and a dot marks the place once it is near.
- **The world map point** sits on the place. Click it to jump there. It stays at the map's edge while the place is
  off screen.

The tile and the arrow show only when the place is on your floor, and not inside an instance. A place the site knows
only by name has no tile, arrow or point: the box and the step show its name.

Turn each off under **Guides** in the settings. See [[Settings reference|Settings-reference]].

## Quest steps and Quest Helper

With the [Quest Helper](https://runelite.net/plugin-hub/show/quest-helper) plugin on, a guide's quest step is
handed to it, since it guides a quest in far more detail.

- **Before the quest starts,** the step says that Quest Helper guides it. The map point and arrow lead you to the
  quest's start.
  - With Quest Helper's **Auto start helper** on, its default, Quest Helper starts when you start the quest.
  - To start it yourself: open the Quest List, right-click the quest, and pick **Start Quest Helper**.
- **Once the quest is under way,** this plugin's step box, tile, arrow and map point step aside, so the two plugins
  never show the way at once.
- **When the quest is finished,** the step is done and the guide moves on.

**Follow with Quest Helper** asks Quest Helper to show the quest, and puts the manual way in chat. Quest Helper does
not read requests from other plugins yet, so for now, start it from the Quest List. The button starts the helper by
itself once Quest Helper reads the request.

The plugin only reads Quest Helper's name in the plugin list and its **Auto start helper** setting. It never changes
Quest Helper's settings or touches its panel.

The step stays with this plugin, with its own text and place, when Quest Helper is off, when you turn off **Hand
quest steps to Quest Helper**, or when Quest Helper has no helper for the quest. Quest Helper has none for Learning
the Ropes, Into the Tombs, The Frozen Door and A Ruff Situation.

## When a guide does not show

| The tab says | What to do |
|---|---|
| osrsindex.com does not offer its guides in RuneLite yet. | The site does not serve guides to the plugin yet. Click **Try again** later. |
| Update the plugin to read osrsindex.com's guides. | The site's guides are in a newer form than this version reads. Update the plugin from the Plugin Hub. |
| Could not load the guides from osrsindex.com. | The site did not answer. Click **Try again**. |
| osrsindex.com does not offer this guide right now. | The site took the guide out of its list for RuneLite, or lists it but does not serve it yet. **Try again** asks once more. Your marks for it stay. |
| Log in to see and keep your progress. | Progress is per character. Log in to the game. |
