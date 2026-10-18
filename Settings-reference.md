# Settings reference

Open the settings from RuneLite's configuration panel: find **OSRS Index** in the plugin list and click its cog.

| Setting | Section | Default |
|---|---|---|
| [Account token](#account-token) | (top) | empty |
| [Worn items and inventory](#worn-items-and-inventory) | What to sync | on |
| [Bank](#bank) | What to sync | on |
| [Skills, quests and diaries](#skills-quests-and-diaries) | What to sync | on |
| [Collection log](#collection-log) | What to sync | on |
| [Location](#location) | What to sync | on |
| [Receive destinations](#receive-destinations) | Walk here from the site | on |

## Account token

Your link token. It is filled in for you when you click **Link with osrsindex.com** and approve this client on the
site. You can also paste one from your account page on osrsindex.com. A token from osrsindex.com starts with
`osrsidx_`. RuneLite hides its value.

- **Empty:** the client is not linked, and nothing is sent, apart from the link request that **Link with
  osrsindex.com** starts. See [[What the plugin sends|What-the-plugin-sends]].
- **Changing it** starts afresh: everything is sent again under the new token, and the site's sync settings are asked
  for again.
- **Clearing it** is not the same as **Unlink this client**: it stops sending, but it does not revoke the link on the
  site. Use the panel's button instead.

## What to sync

*Turn off anything you do not want on your osrsindex.com account.*

Each setting covers several parts of the sync. Turning one off stops sending those parts at once. It does not
remove what was already sent: see [[Privacy and deleting your data|Privacy-and-deleting-your-data]]. Turning one
back on sends the current state with the next sync. osrsindex.com can never turn on a part you turned off.

### Worn items and inventory

Your equipment and the 28 inventory slots.

Covers `equipment` and `inventory`.

### Bank

Your bank, sent when it changes while open.

Covers `bank`, and also `storage` (the looting bag, seed vault, group storage, quiver, costume room, forestry kit
and huntsman's kit) and `grand_exchange` (your Grand Exchange offers).

### Skills, quests and diaries

Account type, combat level, skills, quests, achievement diaries and combat achievement counts.

Covers `account`, `skills`, `quests`, `diaries` and `combat_achievements`, and also `kill_counts` and `vars` (the
progress values, including your current Slayer task).

### Collection log

Obtained/total, plus the items on every log page you open.

Covers `collection_log`.

### Location

Your current in-game position and world. The site keeps the latest point only.

That is the setting's own description. The plugin sends each change, and osrsindex.com says it keeps only the
latest.

Covers `location`. With it off, **Map at my location** in the panel still opens the map at your tile: that is your
browser opening a page, not a sync.

The fields of each part are in [[What the plugin sends|What-the-plugin-sends]].

## Walk here from the site

*Places you send from osrsindex.com's map, routed by Shortest Path.*

### Receive destinations

Keep a connection open to osrsindex.com so a place you pick on its map with "Walk here in RuneLite" is routed here
at once, by Shortest Path. It receives only the places you send, and only while this client is linked and you are
logged in.

Off closes the connection. See [[Walk here from the site|Walk-here-from-the-site]].
