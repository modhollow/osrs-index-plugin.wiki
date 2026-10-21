# Connections it makes

The plugin makes requests to two addresses, both osrsindex.com's: `https://osrsindex.com` and
`wss://relay.osrsindex.com`. It connects to no other server. This page lists every request, when it goes, what it
carries and what comes back. It also lists the messages the plugin passes to other plugins inside your client,
which never leave your computer, and the pages it opens in your browser.

- [Every request at a glance](#every-request-at-a-glance)
- [What every request carries](#what-every-request-carries)
- [Link start](#link-start)
- [Link poll](#link-poll)
- [Sync](#sync)
- [Sync settings](#sync-settings)
- [Unlink](#unlink)
- [The destinations connection](#the-destinations-connection)
- [Guides](#guides)
- [Inside your client](#inside-your-client)
- [Pages it opens in your browser](#pages-it-opens-in-your-browser)

## Every request at a glance

| Request | Method and address | When |
|---|---|---|
| [Link start](#link-start) | `POST https://osrsindex.com/api/v1/tracker/link/start` | When you click **Link with osrsindex.com** or **Get a new code** |
| [Link poll](#link-poll) | `POST https://osrsindex.com/api/v1/tracker/link/poll` | While a code waits: every 15 seconds, for up to 10 minutes |
| [Sync](#sync) | `POST https://osrsindex.com/api/v1/tracker/sync` | Linked: when something changed, 31 seconds after the last stored sync |
| [Sync settings](#sync-settings) | `GET https://osrsindex.com/api/v1/tracker/plugin-config` | Linked and logged in: at the first game tick, then about once an hour |
| [Unlink](#unlink) | `DELETE https://osrsindex.com/api/v1/tracker/token` | Once, when you click **Unlink this client** |
| [Destinations](#the-destinations-connection) | WebSocket to `wss://relay.osrsindex.com/v1/destinations` | Linked, logged in and **Receive destinations** on: held open |
| [Guide list](#guides) | `GET https://osrsindex.com/api/v1/guides` | When you open the Guides tab: at most once an hour. Linked or not |
| [One guide](#guides) | `GET https://osrsindex.com/api/v1/guides/<id>` | When you open a guide, and only when the site changed it since. Linked or not |

Nothing goes out while you are on the login screen, apart from an Unlink you click there or an answer still on its
way.

## What every request carries

- **The plugin's version**, in the header `X-OSRS-Index-Plugin: 1.0.0`. It lets your account page show which version
  each linked client runs, and lets the site tell you when an update is really needed. The destinations connection
  carries it too.
- **Your link token**, as `Authorization: Bearer osrsidx_…`, on every request except link start, link poll and the
  guide downloads. The token is how the site knows the request is yours.
- **Your IP address**, as any request to any website does. The site counts some of its limits per address.

The requests go through RuneLite's own HTTP client, over HTTPS. The plugin adds only the version header to its own
requests, and leaves the client that other plugins use unchanged.

## Link start

Asks for a link code. See [[Installing and linking|Installing-and-linking]].

- **When:** only when you click **Link with osrsindex.com** or **Get a new code**, while you are logged in. An
  unlinked client sends nothing by itself.
- **Carries:** `{"character": "<your character name>"}`, so the approval page can show which character is asking.
  No token.
- **Gets back:** a short code for you to check, a long code for the polls, how long the code lasts, how often to
  poll, and the approval page's address. Without those last three, the plugin uses 10 minutes, 15 seconds and
  `https://osrsindex.com/link?code=<code>`. It opens the site's address only when it is on
  `https://osrsindex.com`.
- **Refusals:** the panel says the code expired, or that the site cannot link by code right now. A
  `player_message` from the site, when there is one, replaces the plugin's own line.

## Link poll

Asks whether you approved the code.

- **When:** while a code waits, every 15 seconds unless the site asks for another interval (never under 5 seconds).
  Sooner when you switch back to RuneLite, but never within 5 seconds of the last link request. Polls wait so that
  link requests, starts included, stay at 4 in any 60 seconds, under the site's 5 a minute. A link start you click
  for is not held back.
- **Carries:** `{"device_code": "<the long code>"}`. Nothing else.
- **Gets back:** "pending", or "approved" with your link token. The token goes into **Account token**, and syncing
  starts.
- **Other answers:** the account has 5 linked clients already, the code expired, or the site cannot link by code;
  the panel says which. A busy site, or no answer, and the plugin asks again in 60 seconds.

## Sync

Sends your character. The fields are in [[What the plugin sends|What-the-plugin-sends]].

- **When:** a part changed, the last stored sync was at least 31 seconds ago, and you are logged in. After a refused
  sync there is no wait: the parts still queued go on the next game tick. After a restart,
  the first sync waits for the [sync settings](#sync-settings), for up to 30 seconds, so a part the site paused does
  not go out first.
- **Carries:** your token, and a JSON body with the changed parts.
- **Gets back:**

| Answer | What the plugin does |
|---|---|
| `200` | The parts are stored. It waits 31 seconds before the next sync. A `config_version` newer than the plugin's sync settings asks for them again, at most once a minute. |
| `400` naming a schema the site does not take | Steps down one schema version and sends again. |
| `400` refusing the part times | Sends the same parts again at once without times, for the rest of the session. |
| Any other `400`, or `415` | Drops the part the site names, or every part sent when it names none, until it next changes. Chat says so. |
| `401` | The link was revoked. Forgets the token, and says so in chat. |
| `409` with `too_many_characters` | The account is full, and nothing was stored. Asks again every 15 minutes. Chat says so once. |
| `413` | Too large. Halves its size aim, or drops a part that was alone, and waits at least 31 seconds. |
| `429`, `5xx`, or no answer | Waits as long as the site's `Retry-After` asks, or 60 seconds, then sends the latest state. |

Any of these may carry a `player_message`, the site's own words to you, which the plugin shows in place of its own
line. See [[Chat messages|Chat-messages]].

## Sync settings

Asks osrsindex.com how it wants this client to sync. What the site can change is in
[[What osrsindex.com can change|What-the-site-can-change]].

- **When:** only while linked and logged in. At the first game tick with a token, then every hour, or as often as the
  site asks: never more often than every 5 minutes, and at least once a day. Sooner when a sync says the settings
  changed, but at most once a minute.
- **Carries:** your token, and the header `Accept: application/json`. No body.
- **Gets back:**

| Answer | What the plugin does |
|---|---|
| `200` with a JSON object | Uses it, each field within the plugin's limits. Asks again after the time it names. |
| `404` | A site without settings: uses the built-in ones. Asks again in an hour. |
| `401`, any other answer, no answer, a body that is not JSON, or one over 2,000,000 bytes | Keeps what it has. Asks again in 5 minutes. |

The plugin keeps the settings in memory only. A restart starts from the built-in ones. Unlinking drops them at once.

## Unlink

Asks osrsindex.com to revoke this client's link.

- **When:** once, when you click **Unlink this client**. Never retried.
- **Carries:** the token being revoked. No body.
- **Gets back:** `204`, revoked, or `401`, already gone. Chat says osrsindex.com confirmed it. Any other answer, or
  none, and chat asks you to revoke the client on your account page.

The plugin forgets the token whatever the answer, so unlinking works offline too.

## The destinations connection

A WebSocket that osrsindex.com sends your map places down. How to use it is in
[[Walk here from the site|Walk-here-from-the-site]].

- **When it is open:** while this client is linked, you are logged in, **Receive destinations** is on, and the site
  has not paused it. Otherwise it is closed.
- **Opening it carries:** your token, the version header, and the subprotocol `osrsindex.destinations.v1`.
- **While open:** a WebSocket ping every 30 seconds, to keep it alive.
- **It receives:**
  - `hello`, with `protocol` 1, which the relay sends first. The plugin listens only after it, and closes a
    connection that sends no `hello` within 10 seconds or names another protocol.
  - `destination`: an `id`, a tile (`x`, `y`, `plane`), a `label`, and `expires_at`. osrsindex.com sends only
    the places you sent from your own account.
  - Anything else is ignored.
- **It sends:** one `ack` for each place, with the place's `id` and a `result`: `routed`, `no_pathing_plugin`,
  `expired` or `invalid`. Nothing else, ever.
- **When it drops:** it reconnects after 15 seconds, doubling each time to at most 5 minutes, give or take a fifth,
  and never sooner than the site's `Retry-After`. osrsindex.com can change these waits.
- **When it stops for good:**
  - the site revoked the link: closed until you link again;
  - another client with the same link connected: closed until you log in again, turn the setting back on or link
    again.

## Guides

Downloads osrsindex.com's guides for the Guides tab. See [[Guides|Guides]].

- **When:** only when you open the Guides tab, or the panel with that tab showing, and when you open a guide. The
  list is kept for an hour. A guide is kept until the list says the site changed it. Nothing goes on a timer, and a
  failed download is asked again only when you click **Try again** or open the tab again.
- **Carries:** the version header and `Accept: application/json`. When the plugin already has the list or the guide,
  also `If-None-Match`, so an unchanged one answers `304` with no body. No token, no body, and nothing about your
  character.
- **Gets back:** the list of guides the site offers in RuneLite, or one guide's sections and steps.

| Answer | What the plugin does |
|---|---|
| `200` with a guide or a list | Shows it, ignoring fields it does not know. |
| `200` with a `version` it does not know | Shows "Update the plugin", and nothing of the guide. |
| `304` | Keeps the copy it has. |
| `404` | A site that does not serve guides yet, or a guide it no longer offers. The tab says which. |
| Anything else, no answer, or a body over 1,500,000 bytes | Keeps any copy it has, and offers **Try again**. |

The plugin keeps guides in memory only. Your progress is kept on your computer, and never sent.

## Inside your client

These messages pass between plugins inside RuneLite, through its event bus. They never leave your computer. Any
plugin in your client can see them.

### To Shortest Path

When a place you sent from the site's map arrives, and Shortest Path is on, the plugin posts one message:

| Namespace | Name | Data |
|---|---|---|
| `shortestpath` | `path` | `target`: the tile, as x, y and plane |

There is no `start`, so the route begins where you stand. The plugin checks that Shortest Path is on by its name in
RuneLite's plugin list. It never sends a place to any other plugin.

### The plugin bus

OSRS Index tells other plugins by the same author that it is present, on the namespace `osrsindex.bus`:

| Message | When | Data |
|---|---|---|
| `hello` | When the plugin starts, and in reply to `discover` | `plugin` `osrsindex`, `name` `OSRS Index`, `version` `1.0.0`, `bus` 1, and empty `accepts` and `posts` lists |
| `discover` | When the plugin starts | `from` `osrsindex` |
| `bye` | When the plugin stops | `plugin` `osrsindex` |

That is all it says on the bus. It carries no character data.

### To Shortest Path, from a guide

**Walk there** on a guide step posts the same `shortestpath` `path` message as a place from the site's map.

### To Quest Helper

**Follow with Quest Helper** on a guide's quest step posts one message:

| Namespace | Name | Data |
|---|---|---|
| `questhelper` | `start` | `quest`: Quest Helper's name for the quest; `source`: `OSRS Index` |

Quest Helper does not read it yet. The plugin also listens for `questhelper` `selected`, which Quest Helper may post
in a later version to say which quest it shows. It reads Quest Helper's name in RuneLite's plugin list and its
**Auto start helper** setting, and never changes Quest Helper's settings.

## Pages it opens in your browser

The plugin opens a page in your browser only when you click something. The browser then loads the page as it does
any other, with your own sign-in on that site.

| You click | It opens |
|---|---|
| **Link with osrsindex.com** | `https://osrsindex.com/link?code=<the code>`, or the approval page the site named, on `https://osrsindex.com` |
| **My character** | `https://osrsindex.com/tracker?character=<your character name>` |
| **Map at my location** | `https://osrsindex.com/map?x=<x>&y=<y>&plane=<plane>`, or the whole map before you log in |
| **Account and linked clients** | `https://osrsindex.com/account#runelite` |
| **More on osrsindex.com**, under a notice | The notice's page, always on `https://osrsindex.com` |
| **Open on osrsindex.com**, on a guide step | The step's page, always on `https://osrsindex.com` |

Every page it opens is on osrsindex.com.
