# Privacy and deleting your data

## Who receives it

Only osrsindex.com. The plugin connects to no other server. osrsindex.com is a website that the RuneLite developers do
not control or verify.

- **What it sends** is in [[What the plugin sends|What-the-plugin-sends]].
- **Every request**, and what comes back, is in [[Connections it makes|Connections-it-makes]].
- **The short version,** with your link token and what the plugin never does, is in
  [[Security and your data|Security-and-your-data]].
- **On the site,** what the plugin sends is shown on your character page, at
  [osrsindex.com/tracker](https://osrsindex.com/tracker), while you are signed in. The site says only you can see it.
- **Location:** osrsindex.com says it keeps your latest point only. The plugin sends each change.
- **Your IP address** reaches osrsindex.com with each request, as with any website you visit.

Places you send from the site's map go to the Shortest Path plugin inside your client, and never leave your computer
from there. Any plugin in your client can see them pass.

## What stays on your computer

The plugin keeps these in your RuneLite profile:
- your link token, in **Account token**;
- the collection log items it has seen;
- your kill counts;
- the item stores it has seen;
- when the item stores and kill counts last changed;
- your progress in each guide, and which guide you follow;
- your bank as you last saw it, for the guides to tell what you own.

Guide progress, and the bank kept for the guides, are never sent by the guides. The plugin collects the collection log, kill counts, item stores and their times
while you play, even while this client is unlinked or their setting is off. They
stay there after you unlink. They are sent only in a sync, only while this client is linked, and only while their
setting is on. Linking, or turning the setting back on, sends what was collected.

## Stop sending

| To stop | Do this |
|---|---|
| One kind of data | Turn its setting off under **What to sync**. See [[Settings reference\|Settings-reference]]. |
| Places from the site's map | Turn off **Receive destinations**. |
| Guide downloads | Turn off **Show guides**, or just do not open the Guides tab. |
| Everything, for now | Turn the plugin off in RuneLite's plugin list. The link stays. |
| Everything, for good | Click **Unlink this client** in the panel. It also revokes the link on the site. |

## Delete what was sent

1. Go to your account page at [osrsindex.com/account](https://osrsindex.com/account), or click **Account and linked
   clients** in the panel.
2. Click **Delete tracker data**.

Unlink first if you do not want the plugin to send it again. Otherwise the next sync starts filling it in once more.

## Revoke a client you cannot reach

Your account page lists each linked client, with **Revoke**. Use it for a client on another computer, or when
**Unlink this client** could not reach the site. A revoked client stops syncing at its next request, and its
destinations connection closes.
