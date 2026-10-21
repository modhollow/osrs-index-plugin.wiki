# Security and your data

This page sums up what leaves your computer, where it goes, what protects it, and what the plugin never does. Each
section links to the page with every detail.

- [At a glance](#at-a-glance)
- [Where it goes](#where-it-goes)
- [Your link token](#your-link-token)
- [What osrsindex.com can and cannot do](#what-osrsindexcom-can-and-cannot-do)
- [What the plugin never does](#what-the-plugin-never-does)
- [Inside your client](#inside-your-client)
- [On your computer](#on-your-computer)
- [Security review](#security-review)
- [Reporting a security problem](#reporting-a-security-problem)

## At a glance

| What leaves your computer | Goes to | When | Needs a link |
|---|---|---|---|
| Your character name, to get a link code | osrsindex.com | When you click **Link with osrsindex.com** | No |
| The link code, to ask whether you approved it | osrsindex.com | Every 15 seconds while a code waits, for up to 10 minutes | No |
| Your character: gear, bank, skills, quests and the rest | osrsindex.com | When something changed, at most once every 31 seconds | Yes |
| A request for the site's sync settings, with no body | osrsindex.com | About once an hour | Yes |
| Unlink | osrsindex.com | Once, when you click **Unlink this client** | Yes |
| An answer for each map place you sent | relay.osrsindex.com | While linked, logged in and **Receive destinations** is on | Yes |
| A request for a guide, with nothing about you | osrsindex.com | When you open the Guides tab or a guide | No |

Every request also carries the plugin's version number, and your IP address reaches osrsindex.com as it does with
any website you visit.

Field by field, the sync is in [[What the plugin sends|What-the-plugin-sends]]. Every request, with what it carries
and what comes back, is in [[Connections it makes|Connections-it-makes]].

## Where it goes

- **Only osrsindex.com**, at `https://osrsindex.com` and `wss://relay.osrsindex.com`. The plugin contacts no other
  server: no analytics, no advertising, no third-party service.
- **Always encrypted:** HTTPS for requests, and a secure WebSocket for the places you send from the site's map.
- **Through RuneLite's own HTTP client.** The plugin adds one header, its version number, to its own requests only.
- **Every page it opens in your browser is on osrsindex.com,** and it opens one only when you click something.
- **osrsindex.com is not run by RuneLite.** RuneLite's Plugin Hub shows this warning before you install: the site
  is not controlled or verified by the RuneLite developers.

## Your link token

Linking gives this client a **link token**, a string that starts `osrsidx_`. It is how osrsindex.com knows a sync is
yours.

- **You never type a password into the plugin.** You approve the client on osrsindex.com in your own browser, and
  the token comes back to the plugin by itself. The plugin never sees your RuneScape or Jagex login, and never sends
  anything that would let someone log in as you.
- **Where it is kept:** in your RuneLite profile, as the **Account token** setting. RuneLite hides its value in the
  settings panel. Like every RuneLite setting, it is stored as plain text, goes wherever your RuneLite profile goes
  (such as RuneLite's own profile sync, if you use it), and can be read by other plugins you install. Install
  plugins you trust.
- **Where it goes:** only to osrsindex.com and its relay, in the request's `Authorization` header. Never in an
  address, never in chat, never in RuneLite's log, never to another plugin. A token with anything but the site's
  own characters in it, such as a space picked up by a paste, is cleaned or never sent.
- **What it can do:** send syncs to your character page, read the plugin's sync settings, and receive the places
  you send from the site's map. It cannot read what is on your character page, and it cannot sign in to your
  osrsindex.com account.
- **If you think someone has it:** click **Unlink this client**, or **Revoke** that client on your account page.
  osrsindex.com stops accepting the token at once. **Delete tracker data** on the same page removes what was sent.
- **Never paste your token anywhere** other than the plugin's **Account token** setting. Neither the plugin nor
  osrsindex.com will ask you for it in chat, by email or in a message.

## What osrsindex.com can and cannot do

The plugin reads sync settings from the site, so the site can adjust it without a plugin update. Those settings are
only data: the plugin checks each one and holds it within its own limits.

- **It can** pause a part of the sync, choose which progress values go within the plugin's limits, change waits
  within limits, pause Walk here, and show a one-line notice in the panel.
- **It can never** run code in your client, turn on a part you turned off, collect values the plugin excludes
  (Leagues, the player-owned house, interface settings and options, debug, account details), reach a value this
  release knows except under its own name from the plugin's list, sync more often than every 31 seconds, or open a
  page on any other site.
- **Text from the site is only text.** Notices, messages, guide steps and item names are shown as plain text in the
  panel, in chat, on the world map and in the step box. Markup in them is shown, never drawn, so the site cannot make
  your client load a picture from somewhere else or style a chat line.
- **Guides** from the site are text, places and conditions. The plugin shows them and checks the conditions against
  your character on your computer. A guide cannot make the plugin send anything.

Every limit is in [[What osrsindex.com can change|What-the-site-can-change]].

## What the plugin never does

- **Send anything about your character before you link.**
- **Send your password,** your RuneScape or Jagex login, or anything that would let someone log in as you.
- **Send chat.** It reads only the game's own kill count lines, and sends the name and the number in them.
- **Send another player's data.** Not their name, their gear, or their collection log or Adventure Log when you
  look at it. When the plugin cannot tell whose collection log is open, it reads nothing from it.
- **Read or send anything on a world whose progress is not your account's own:** Leagues, Deadman, beta, quest
  speedrunning, tournament, Fresh Start, PvP Arena and Last Man Standing worlds. Back on a normal world, it starts
  again from your own data.
- **Send a part you turned off,** whatever osrsindex.com asks.
- **Contact any server but osrsindex.com.**
- **Play for you.** It never clicks, moves, types into chat or takes a game action. Walk here and guides only show
  you the way.
- **Change another plugin's settings.** It reads only whether Shortest Path and Quest Helper are on, and Quest
  Helper's **Auto start helper** setting.
- **Load code from anywhere.** Everything the site sends is data.

## Inside your client

Some features pass a message to another plugin in your client: a map tile to Shortest Path, a quest name to Quest
Helper, and a short "OSRS Index is here" message to plugins by the same author. These messages never leave your
computer, but any plugin in your client can see them. They carry no character data and never your token. The full
list is in [[Connections it makes|Connections-it-makes]], under "Inside your client".

## On your computer

The plugin keeps these in your RuneLite profile, on your computer:

| What | Why | Sent? |
|---|---|---|
| Your link token (**Account token**) | To sync as your account | Only as the request's authorization, to osrsindex.com |
| The collection log items seen | RuneLite can read them only while their page is open | In a sync, while linked and the setting is on |
| Kill counts | The game shows each one only when it goes up | In a sync, while linked and the setting is on |
| Item stores seen | RuneLite can read a store only while it is open or checked | In a sync, while linked and the setting is on |
| When the item stores and kill counts last changed | So the site can date them | In a sync, with those parts |
| Your progress in each guide, and which guide you follow | So a guide picks up where you left it | Never |
| The items in your bank, as you last saw it | So a guide can tell what you own | Never |

**Unlink this client** forgets the token. The rest stays in your profile until you remove the plugin's settings from
RuneLite. How to stop sending, and how to delete what was sent, is in
[[Privacy and deleting your data|Privacy-and-deleting-your-data]].

## Security review

The plugin had a full security review on 2026-10-20, before it went to the Plugin Hub. It covered:
- the link token and every request;
- everything the plugin reads from osrsindex.com and its relay: sync settings, guides and map places;
- what the plugin reads from the game and from other plugins;
- RuneLite's and Jagex's rules for plugins.

Version 1.0.0 fixes everything it found. In short:
- **Worlds with their own progress** (Leagues, Deadman and the rest above) no longer sync; before, they could replace
  your character's data on the site.
- **Text from the site** is shown as text everywhere, so it cannot load a picture from another server or style a
  chat line.
- **The token** is cleaned and checked before it is ever sent, so a bad paste cannot end up in RuneLite's log, and
  Unlink always forgets it.
- **Progress values** the site picks are held to the plugin's own list, and settings, options and account details
  are excluded by name and number.
- **Answers from the site** are size-limited and checked, so a broken or hostile answer cannot freeze the client,
  stop syncing, or fill your chat.
- **Another player's collection log** is never read when the plugin cannot tell whose it is.

## Reporting a security problem

Open an issue on the [issues page](https://github.com/modhollow/osrs-index-plugin/issues) and say it is a security
problem. Describe what you saw, but leave out your token and any steps that would let someone else abuse it. The
details can then be shared privately.
