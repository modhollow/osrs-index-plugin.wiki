# OSRS Index

OSRS Index is a RuneLite plugin that syncs your character to your own [osrsindex.com](https://osrsindex.com)
account, and brings the site into the game. This wiki describes version 1.0.0.

![The OSRS Index panel, linked](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-linked.png)

**You need a free osrsindex.com account to link it.** Make one at
[osrsindex.com/account](https://osrsindex.com/account) with just your email address. The site emails you a code,
and the same code creates the account.

## What it does

- **Character sync.** Gear, bank and item stores, skills, quests, diaries, combat achievements, collection log,
  slayer, kill counts, Grand Exchange offers and location go to your osrsindex.com account. See
  [[What the plugin sends|What-the-plugin-sends]].
- **One-click linking.** No token to paste and no code to type. See
  [[Installing and linking|Installing-and-linking]].
- **Guides.** Follow osrsindex.com's step-by-step guides in the panel, as Quest Helper shows a quest, with quest
  steps handed to Quest Helper. No link needed. See [[Guides|Guides]].
- **Walk here from the site.** Pick a place on osrsindex.com's map, and this client routes you there with the
  Shortest Path plugin. See [[Walk here from the site|Walk-here-from-the-site]].
- **A panel** with your last sync and buttons to your character page, the map at your location and your account.
  See [[The panel|The-panel]].

## Your data, in short

osrsindex.com is a website that the RuneLite developers do not control or verify. The plugin connects to it, and
to no other server.

- **Before you link,** it sends nothing about your character. When you click **Link with osrsindex.com**, it sends
  your character name to get a link code, then asks every 15 seconds whether you approved the code, for up to 10
  minutes.
- **Guides,** when you open the Guides tab, are downloaded from osrsindex.com, linked or not. Those requests carry
  no token and nothing about your character, and your progress stays on your computer.
- **Once linked,** it sends your character's data to your account: only what changed, and 31 seconds after the
  last stored sync. Each group of data can be turned off in the settings.
- **It listens** for the map places you send from the site, unless you turn off **Receive destinations**.
- **About once an hour** it asks osrsindex.com for its sync settings. The site can pause parts and add progress
  values, within the plugin's exclusions and size limit. It can never turn on a part you turned off.
- **Unlink this client** in the panel stops all of it, and revokes the link on the site. **Delete tracker data** on
  your account page removes what was sent.

Your link token, and what the plugin never does, are in [[Security and your data|Security-and-your-data]]. Every
request is in [[Connections it makes|Connections-it-makes]]. What the site can and cannot change is in
[[What osrsindex.com can change|What-the-site-can-change]].

## Pages

| Page | What it covers |
|---|---|
| [[Installing and linking\|Installing-and-linking]] | Install from the Plugin Hub, make an account, link, unlink |
| [[Security and your data\|Security-and-your-data]] | What leaves your computer, your link token, and what the plugin never does |
| [[What the plugin sends\|What-the-plugin-sends]] | Every part of the sync, field by field, and when it goes |
| [[Connections it makes\|Connections-it-makes]] | Every request, what it carries and what comes back |
| [[What osrsindex.com can change\|What-the-site-can-change]] | The site's sync settings, and their limits |
| [[The panel\|The-panel]] | Every state of the sidebar panel |
| [[Guides\|Guides]] | Following a guide step by step, and quest steps in Quest Helper |
| [[Walk here from the site\|Walk-here-from-the-site]] | Sending a place from the site's map to Shortest Path |
| [[Chat messages\|Chat-messages]] | Every line the plugin puts in chat |
| [[Settings reference\|Settings-reference]] | Every setting, and what it turns off |
| [[Privacy and deleting your data\|Privacy-and-deleting-your-data]] | Who sees it, what stays on your computer, how to remove it |
| [[Troubleshooting and FAQ\|Troubleshooting]] | Common problems and questions |
| [[Version history\|Version-history]] | What changed in each release |

## Source

The source is at [github.com/modhollow/osrs-index-plugin](https://github.com/modhollow/osrs-index-plugin), under
the BSD 2-Clause license. Report a problem on its
[issues page](https://github.com/modhollow/osrs-index-plugin/issues).
