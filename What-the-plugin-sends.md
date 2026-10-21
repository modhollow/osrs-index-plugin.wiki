# What the plugin sends

Everything the plugin sends goes to osrsindex.com, over HTTPS, and nowhere else. The requests themselves, with their
headers and answers, are in [[Connections it makes|Connections-it-makes]].

- [Before you link](#before-you-link)
- [The sync](#the-sync)
- [Each part, field by field](#each-part-field-by-field)
- [When it sends](#when-it-sends)
- [What it never sends](#what-it-never-sends)
- [What stays on your computer](#what-stays-on-your-computer)
- [An example sync](#an-example-sync)

## Before you link

Until this client is linked, the plugin sends nothing until you click **Link with osrsindex.com** (or **Get a new
code**) in the panel. At login it only says in chat how to link.

- **When you click**, it asks osrsindex.com for a link code. The request carries your character name, so the
  approval page can show which character is asking.
- **While that code waits**, for up to 10 minutes, it asks every 15 seconds whether you approved it. Those requests
  carry only the code.
- **Nothing else** about you. The sync, the sync settings, the destinations connection and Unlink all need a link.
  When you open the Guides tab, the plugin downloads guides, linked or not, but those requests send nothing about
  your character. See [[Guides|Guides]].

## The sync

Once linked, the plugin sends your character in one kind of request: a **sync**, a `POST` to
`https://osrsindex.com/api/v1/tracker/sync` with your link token. Its body is JSON, with these fields every time:

| Field | What it is |
|---|---|
| `schema` | The version of the body's format, 5 in this release. Against an older site, the plugin steps down. |
| `character` | The name of the character you are logged in as. |
| `captured_at` | When the body was built, in UTC, to the second. |
| `captured` | When the plugin read the parts it keeps between syncs (`bank`, `storage`, `kill_counts`), when those are older than `captured_at`. Left out when there are none. |

Then come the **parts** that changed since the last stored sync. A part that did not change is left out, and the
site keeps what it had.

## Each part, field by field

Each part has a body key, and a setting that turns it off. Item IDs are the game's, unnoted: a noted item is sent as
the plain item.

| Part | Body key | Turned off by |
|---|---|---|
| [Location](#location) | `location` | **Location** |
| [Account type and combat level](#account-type-and-combat-level) | `account` | **Skills, quests and diaries** |
| [Worn items](#worn-items-and-inventory) | `equipment` | **Worn items and inventory** |
| [Inventory](#worn-items-and-inventory) | `inventory` | **Worn items and inventory** |
| [Skills](#skills) | `skills` | **Skills, quests and diaries** |
| [Achievement diaries](#achievement-diaries) | `diaries` | **Skills, quests and diaries** |
| [Combat achievements](#combat-achievements) | `combat_achievements` | **Skills, quests and diaries** |
| [Quests](#quests) | `quests` | **Skills, quests and diaries** |
| [Grand Exchange offers](#grand-exchange-offers) | `grand_exchange` | **Bank** |
| [Kill counts](#kill-counts) | `kill_counts` | **Skills, quests and diaries** |
| [Item stores](#item-stores) | `storage` | **Bank** |
| [Bank](#bank) | `bank` | **Bank** |
| [Collection log](#collection-log) | `collection_log` | **Collection log** |
| [Progress values](#progress-values) | `vars` | **Skills, quests and diaries** |

The settings are all under **What to sync**, and all on by default. See [[Settings reference|Settings-reference]].

### Location

- **Fields:** `x`, `y` and `plane` of your tile, and `world`.
- **Inside an instance**, such as a raid, it is the tile's real-world position, not the instance's.
- **When:** checked every 5 game ticks (3 seconds), and sent when it changed.
- osrsindex.com says it keeps the latest point only. The plugin sends each change.

### Account type and combat level

- **Fields:** `type`, one of `normal`, `ironman`, `ultimate_ironman`, `hardcore_ironman`, `group_ironman`,
  `hardcore_group_ironman` or `unranked_group_ironman`; and `combat_level`.
- **When:** at login, and when either changes (checked every 3 seconds).

### Worn items and inventory

- **`equipment`:** the 11 slots `head`, `cape`, `amulet`, `weapon`, `body`, `shield`, `legs`, `gloves`, `boots`,
  `ring` and `ammo`. Each holds the item's `id` and `quantity`, or nothing when empty.
- **`inventory`:** the 28 inventory slots in order, each the same way.
- **When:** when either changes.

### Skills

- **Fields:** for each skill, its real `level` (1 to 99, not boosted or drained) and its `xp`.
- **When:** at login, and when a stat changes.

### Achievement diaries

- **Fields:** for each of the 12 regions, whether `easy`, `medium`, `hard` and `elite` are complete. The regions
  are `ardougne`, `desert`, `falador`, `fremennik`, `kandarin`, `karamja`, `kourend`, `lumbridge`, `morytania`,
  `varrock`, `western` and `wilderness`.
- **When:** at login, and when one completes (checked every 3 seconds).

### Combat achievements

- **Fields:** how many tasks you completed in each tier: `easy`, `medium`, `hard`, `elite`, `master` and
  `grandmaster`. Which tasks are done is in [progress values](#progress-values).
- **When:** at login, and when one completes (checked every 3 seconds).

### Quests

- **Fields:** your quest `points`, and each quest's state by its name: `not_started`, `in_progress` or `finished`.
- **When:** at login, and when your quest points change.

### Grand Exchange offers

- **Fields:** for each occupied slot (up to 8): `slot`, `item_id`, `state`, `price`, `total` (the quantity
  offered), `sold` (how many traded so far) and `spent` (the coins so far). `state` is one of `buying`, `bought`,
  `selling`, `sold`, `cancelled_buy` or `cancelled_sell`.
- **When:** when an offer changes.

### Kill counts

- **Fields:** a name and a count for each boss or activity, up to 500 of them.
- **Where they come from:** the game's own chat lines, such as "Your Vorkath kill count is: 123.", "Your completed
  Theatre of Blood count is: 5." or "Your Canifis Rooftop lap count is: 40.". The plugin reads only lines in that
  shape, and takes only the name and the number from them. No other chat is read or sent.
- **When:** when a count changes. The counts build up over time, because the game shows each one only when it goes
  up.

### Item stores

- **Fields:** the items in each store you opened or checked: `looting_bag`, `seed_vault`, `group_storage` (group
  ironman shared storage), `quiver` (Dizana's quiver), `poh_costumes` (the costume room), `forestry_kit` and
  `huntsmans_kit`. Empty slots are left out.
- **When:** when you open or check one, and it changed. RuneLite can read a store only then.
- Each sync of this part carries every store seen so far, from your RuneLite profile.

### Bank

- **Fields:** each item in your bank with its `id` and `quantity`, up to 2,000. Placeholders and bank fillers are
  left out.
- **When:** when it changes while open. RuneLite can read the bank only while it is open.

### Collection log

- **Fields:** `obtained` and `total`, from the game's own counters, and `items`: each obtained item with its `id`
  and `quantity`, up to 3,000.
- **The item list fills in as you browse.** RuneLite can read a collection log item only while its page is on
  screen. The list grows as you open pages, and it is kept in your RuneLite profile. To fill it at once, open the
  log and click through each tab. `obtained` and `total` are always right.
- **Only your own log.** Another player's log, seen through a player-owned house's Adventure Log, is not read.
- **When:** at login, when the counters change (checked every 3 seconds), and as you browse the log.

### Progress values

- **Fields:** about 2,200 of the game's progress values (varbits and varps), each by its RuneLite name and its
  number. In this release that is 1,774 varbits and 411 varps, in these groups: combat achievement tasks,
  achievement diary tasks, slayer, quest progress, music unlocks, clues, minigames, pets, fairy rings and prayer
  unlocks.
- **Slayer:** while you have a Slayer task, also `SLAYER_TASK_NAME` and `SLAYER_TASK_AREA`, the task's name and its
  area when it has one, as RuneLite's own Slayer plugin reads them.
- **Never included:** values for Leagues, the player-owned house, interface settings and options, debug, or account
  details such as bank PIN state, account credit or display name changes.
- **When:** checked every 25 game ticks (15 seconds), and sent when any changed.
- osrsindex.com can add values to this list, or replace it, within the same exclusions. See
  [[What osrsindex.com can change|What-the-site-can-change]].

## When it sends

- **It notices changes,** from the game's events and from checking the parts above every 3 or 15 seconds.
- **It waits 31 seconds after a stored sync**, the site's limit plus one second. One request carries every part
  that changed meanwhile. After a refused sync it does not wait: the parts still queued go on the next game tick.
- **At login, everything goes once,** except the bank, which goes when you next open it. Everything also goes when
  you link, and when you turn a setting back on.
- **A failed sync loses nothing.** A change stays queued until the site confirms it stored it. After a busy or
  unreachable site, the plugin waits 60 seconds, or as long as the site asks, and sends the latest state.
- **Logging out drops the queue.** Everything except the bank is read again at the next login. A bank that was not
  stored yet goes only after you open the bank again, so stay logged in until the panel shows a sync with bank.
- **Size.** One request aims to stay under 120,000 bytes, below the site's limit of 131,072. Parts go in the order
  of the table above, and a part that does not fit waits for the next sync. A part too large on its own still goes,
  alone. If the site refuses a request as too large, the plugin halves the aim (down to 16,000 bytes) and waits
  before it tries again.
- **A refused part** waits until it next changes. See [[Chat messages|Chat-messages]].

osrsindex.com can change several of these waits, within limits the plugin sets. See
[[What osrsindex.com can change|What-the-site-can-change]].

## What it never sends

- Anything before you link, apart from your character name to get a code when you click **Link with
  osrsindex.com**.
- Your password, your RuneScape login, or anything that would let someone log in as you.
- Chat, apart from the name and number in a kill count line.
- Other players: names, gear or anything else. Not even their collection log.
- Anything from a world whose progress is not your account's own: Leagues, Deadman, beta, quest speedrunning,
  tournament, Fresh Start, PvP Arena and Last Man Standing worlds. On those the plugin reads, keeps and sends nothing
  for the sync, and starts again when you are back on a normal world.
- Values for the player-owned house, interface settings and options, or account details, whatever osrsindex.com
  asks.
- A part you turned off, whatever osrsindex.com asks.

## What stays on your computer

The plugin keeps a few things in your RuneLite profile, so they survive a restart. It collects the last four while
you play, even while this client is unlinked or their setting is off. Linking, or turning the setting back on,
sends what it collected.

| What | Why |
|---|---|
| Your link token (**Account token**) | To sync as your account. RuneLite hides its value in the settings panel. |
| The collection log items seen | RuneLite can read them only while their page is open. |
| Kill counts | The game shows each one only when it goes up. |
| Item stores seen | RuneLite can read a store only while it is open or checked. |
| When the item stores and kill counts last changed | So the site can date them. |
| Your progress in each guide, and which guide you follow | So a guide picks up where you left it. Never sent. |
| The items in your bank, as you last saw it | So a guide can tell what you own. Never sent. |

The bank the sync sends is held in memory only, until you log out. The guides' copy keeps only item ids and amounts.

## An example sync

A sync after you opened the bank and walked a few tiles, shortened:

```json
{
  "schema": 5,
  "character": "Zezima",
  "captured_at": "2026-10-18T14:02:31Z",
  "captured": { "bank": "2026-10-18T14:02:10Z" },
  "location": { "x": 3164, "y": 3487, "plane": 0, "world": 302 },
  "bank": [
    { "id": 995, "quantity": 1250000 },
    { "id": 4151, "quantity": 1 }
  ]
}
```
