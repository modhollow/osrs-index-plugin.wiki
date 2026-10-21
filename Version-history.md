# Version history

## 1.0.0 (2026-10-20)

The first release for the RuneLite Plugin Hub. Everything in 0.5.0, plus the fixes from a full security review. See
[[Security and your data|Security-and-your-data]].

- **No sync from worlds with their own progress.** On Leagues, Deadman, beta, quest speedrunning, tournament, Fresh
  Start, PvP Arena and Last Man Standing worlds the plugin reads and sends nothing, so they can no longer replace
  your character's data on the site.
- **Text from osrsindex.com is shown as text** in the panel, tooltips, chat, the world map and the step box. Markup
  in it is never drawn.
- **The link token** is cleaned of spaces and invisible characters from a paste, checked before it is sent, and
  never written to RuneLite's log. Unlink always forgets it, even when the site cannot be reached.
- **Progress values chosen by the site** are held to the plugin's own list, or to new values named as progress.
  Interface options, colours and account details such as bank PIN state are excluded.
- **Another player's collection log** is never read when the plugin cannot tell whose it is.
- **A refused sync** waits 31 seconds before the next, and says so in chat once, not every few seconds.
- **Answers from the site and its relay** are size-limited, and a broken one can no longer freeze the client, stop
  syncing or leave linking stuck. Guide item names are looked up once, not once per line.
- **The Guides panel** builds only while it is on screen, and folds long pick-up lists as it folds lists to bring.

## 0.5.0 (2026-10-20)

- **Guides.** A Guides tab follows osrsindex.com's step-by-step guides in game, as Quest Helper shows a quest: the
  current step's text, items to bring checked against your inventory and bank, requirements checked against your
  character, a step box on the game screen, the step's tile outlined, a minimap arrow, a world map point, and Walk
  there with Shortest Path. Steps tick themselves when
  your character completes them. Progress stays in your RuneLite profile, per character. See [[Guides|Guides]].
- **Quest steps go to Quest Helper** when it is on: this plugin leads you to the quest's start, then hides its box
  and markers while Quest Helper guides the quest, and moves on when it is finished.
- **Guides download without a link,** only when you open the Guides tab, and carry nothing about your character.

## 0.4.0 (2026-10-18)

- **osrsindex.com can adjust the plugin without an update.** Once linked, the plugin asks the site for its sync
  settings about once an hour. The site can pause a part, choose which progress values go, change waits within
  limits, pause Walk here, and show a notice in the panel. It can never turn on what you turned off. See
  [[What osrsindex.com can change|What-the-site-can-change]].
- **The site's own words.** When the site refuses or delays a sync or a link, it can say why, and the plugin shows
  that in place of its own line.
- **An unlinked client sends nothing until you click Link with osrsindex.com.** At login it only says in chat how to
  link. It used to ask osrsindex.com for a link code by itself at each login.
- **Unlink revokes the link on the site,** so it stops working anywhere and no longer counts toward your 5 linked
  clients. It still unlinks at once when offline, and chat says whether the site confirmed it.
- **Every request names the plugin version,** so your account page can show which version each client runs.
- **Walk here answers every place.** The site's map now hears whether a place was routed, and if not, why: Shortest
  Path off, expired, or unreadable. Only a routed place shows as received.
- **The destinations connection** listens only once osrsindex.com's relay has said it speaks the same protocol.
- **The bank, item stores and kill counts are dated** by when the plugin read them, not by when they were sent.
- **A refused part no longer holds up the rest.** Only the part the site refused waits for its next change. A part
  too large on its own is dropped until it changes, and the plugin always waits after a request that was too large.
- **My character** opens the page of the character you are logged in as, not the account's first.
- **Slayer:** a task name with a hard space at either end no longer fails a sync, and a boss task the game's data
  cannot name is sent without a name instead of stopping syncs.
- **The right-click "OSRS Wiki" entry is gone,** with its **Right-click lookups** setting. RuneLite's own Wiki plugin
  does the same.
- The sidebar and Plugin Hub icons are osrsindex.com's compass rose.
- The panel's text no longer runs past the sidebar's edge.
- Built for RuneLite 1.13.2.

## 0.3.0 (2026-10-02)

- **The right-click entry is now "OSRS Wiki",** and opens the Old School RuneScape Wiki. It used to read "OSRS Index"
  and open osrsindex.com's search, which the site has retired.
- The panel names osrsindex.com/tracker as the place to see your character.

## 0.2.0 (2026-10-01)

- **Your current Slayer task**, its name and area, is sent with the progress values.
- **A full account** (10 characters) is handled: nothing is stored for an 11th character, chat says so once, the
  panel says why, and the plugin tries again every 15 minutes.
- An icon for the Plugin Hub listing.

## 0.1.0 (2026-09-28)

The first public version, on GitHub.

- **Character sync:** worn items, inventory, bank, account type and combat level, skills, quests, achievement
  diaries, combat achievements, collection log, location, progress values, item stores, kill counts and Grand
  Exchange offers.
- **One-click linking** from the panel, with a code you approve on the site.
- **The panel**, with the last sync and buttons to your character page, the map at your location and your account.
- **Walk here from the site**, routed by Shortest Path, on by default.
- **A right-click entry** beside Examine on items and NPCs.
