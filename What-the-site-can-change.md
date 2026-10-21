# What osrsindex.com can change

A new plugin version reaches you only after a Plugin Hub review. So that osrsindex.com can adjust the plugin sooner,
the plugin reads **sync settings** from the site, about once an hour, while this client is linked and you are
logged in. The request is in [[Connections it makes|Connections-it-makes]].

Settings from the site are only data. The plugin checks each one, holds it within its own limits, and ignores
anything it does not know. Without them, or when the site cannot be reached, the plugin works exactly as this wiki
describes, on its built-in values.

## What the site can never do

- **Run anything.** The plugin never loads code, scripts or pages from the site's settings.
- **Turn on what you turned off.** A part you switched off in the plugin's settings stays off. The site can only
  pause more.
- **Send more than [[What the plugin sends|What-the-plugin-sends]] lists.** It can add progress values, or replace
  the list, within the limits below, and change nothing else that is sent. Values for Leagues, the player-owned
  house, interface settings and options, debug and account details are refused, under any name.
- **Shorten the wait after a stored sync** below 31 seconds, which is the site's own limit plus a second.
- **Send you to another site.** A notice's button opens a page on osrsindex.com only.

## What the site can change

| What | Built-in | The site can set |
|---|---|---|
| Pause a part, such as the bank | nothing paused | any part, by its body key |
| Which progress values go | the built-in list of about 2,200 | add values, or replace the list, within the limits below |
| Pause Walk here | on | off for a while: the destinations connection closes, and the panel says osrsindex.com has paused it |
| A notice | none | one line at the top of the panel, and once in chat if it asks |
| The wait after a stored sync | 31 seconds | 31 seconds to 1 hour |
| The wait after a busy site that names no wait | 60 seconds | 30 seconds to 1 hour |
| The wait while your account is full | 15 minutes | 1 minute to 1 day |
| The size aim for one sync | 120,000 bytes | 16,000 to 125,000 bytes |
| How often cheap parts are checked | every 5 game ticks | every 1 to 100 game ticks |
| How often progress values are checked | every 25 game ticks | every 5 to 1,000 game ticks |
| The destinations connection's first reconnect wait | 15 seconds | 15 seconds to 10 minutes |
| Its longest reconnect wait | 5 minutes | 1 minute to 1 hour |
| How often to ask for these settings | 1 hour | 5 minutes to 1 day |
| The newest sync format to use | 5 | 1 to 5 |

A value outside its range is held at the nearest end of it.

### Progress values

- **Add** sends the built-in list plus the site's. **Replace** sends only the site's.
- **A value this release knows** goes only under its own RuneLite name, and only when it is on the plugin's built-in
  list. So the site can drop values or put them back, but cannot reach a setting or an account value by giving its
  number a progress name.
- **A value newer than this release** goes only under a progress name: one with quest, diary, combat achievement,
  slayer, music, clue, minigame, pet, fairy ring or prayer unlock in it, as RuneLite names those.
- Either way the plugin refuses any name that matches its exclusions: names for Leagues, the player-owned house,
  settings and options, temporary values, debug, toggles, hiding, filters, selections, scrolling, menus, interfaces,
  tabs, colours, prompts, bans, the bank PIN, the account, login, display names and bonds. It also refuses the number
  of any excluded value, and a few names the site keeps for itself.
- The site can list at most 4,000 varbits and 1,000 varps, and the whole part must stay within about 100,000 bytes.
  Values past either limit are ignored.
- A value the game will not let RuneLite read is skipped for the rest of the session.

So a new quest or minigame can be tracked without a plugin update.

### Notices

- **Text:** 1 to 300 characters of plain text. Markup shows as text, and is never drawn.
- **Button:** optional. It appears only when its page is on osrsindex.com.
- **Chat:** optional, once per notice while the client runs.

Settings without a notice clear the panel's notice.

## The site's own words

Any refusal or wait the site answers, on a sync or while linking, may carry a `player_message`: 1 to 300 characters
of plain text for you. The plugin then shows it in place of its own line. See [[Chat messages|Chat-messages]] and
[[The panel|The-panel]].

## How fast a change reaches you

- **After RuneLite starts, or after you link,** the first sync waits up to 30 seconds for the site's settings, so
  a part the site paused does not go out first.
- **While you play,** a stored sync can say the settings changed. The plugin then asks for them within about a
  minute.
- **Otherwise,** about once an hour.

The plugin keeps the settings in memory only. Each restart, and each unlink, starts again from the built-in values.
