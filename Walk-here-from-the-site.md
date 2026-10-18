# Walk here from the site

Pick a place on osrsindex.com's map and click **Walk here in RuneLite**. This client hands it to the
[Shortest Path](https://runelite.net/plugin-hub/show/shortest-path) plugin, which draws the route from where you
stand.

![Walk here from the site](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/walk-here.png)

## Set it up

1. Install **Shortest Path** from the Plugin Hub, and turn it on.
2. Link OSRS Index. See [[Installing and linking|Installing-and-linking]].
3. Leave **Receive destinations** on, under *Walk here from the site* in OSRS Index's settings. It is on by default.

The panel's last line then says "Listening for osrsindex.com destinations." while you are logged in.

How the route looks, and which teleports and transports it uses, is set in Shortest Path's own settings.

## How it works

- **A connection stays open** to osrsindex.com while this client is linked, you are logged in and **Receive
  destinations** is on. Turn the setting off to close it. The connection is described in
  [[Connections it makes|Connections-it-makes]].
- **It receives only places.** osrsindex.com sends down it only the places you send from your own account.
- **Each place goes to Shortest Path**, inside your client. It never goes to any other plugin, and there is no
  setting to change that.
- **Each place is answered** to the site with what became of it, so the map can say so:

| What happened | Chat | The site hears |
|---|---|---|
| Routed | osrsindex.com: routing to *place* (x, y, plane) with Shortest Path. | `routed`. Only this makes the map say the place was received. |
| Shortest Path is not on | osrsindex.com sent *place* (x, y, plane), but Shortest Path is not on. | `no_pathing_plugin` |
| The place is past its expiry time, allowing 30 seconds for clock differences | nothing | `expired` |
| The place is not one this version can read | nothing | `invalid` |
| A place already routed, sent again after a reconnect | nothing | `routed`, and it is not routed twice |

*place* is the label you gave the place on the site. Markup in it shows as text.

Any answer stops the site sending that place again. So if Shortest Path was off, turn it on, then send the place
again from the map.

## Limits

- **A tile:** x and y from 0 to 16,383, and plane from 0 to 3.
- **A label:** 1 to 100 characters.
- **Only while logged in.** The connection is closed while you are logged out. A place is routed only if it
  reaches this client while you are logged in and before it expires.
- **One client per link.** If another RuneLite client with the same link connects, that client takes over, and this
  panel says so. Log in again here, or turn **Receive destinations** off and on, to take it back.
- **osrsindex.com can pause it** for a while. The panel then says "Not listening: osrsindex.com has paused
  destinations for now." See [[What osrsindex.com can change|What-the-site-can-change]].

## When it does not route

See [[Troubleshooting and FAQ|Troubleshooting]], and the panel's last line, described in [[The panel|The-panel]].
