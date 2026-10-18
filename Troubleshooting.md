# Troubleshooting and FAQ

**Linking**
- [I approved on the site, but the panel still shows the code](#i-approved-on-the-site-but-the-panel-still-shows-the-code)
- [The panel says the code expired](#the-panel-says-the-code-expired)
- [The panel says my account already has 5 linked clients](#the-panel-says-my-account-already-has-5-linked-clients)
- [The panel says osrsindex.com cannot link by code right now](#the-panel-says-osrsindexcom-cannot-link-by-code-right-now)
- [Chat says my token does not look like one from osrsindex.com](#chat-says-my-token-does-not-look-like-one-from-osrsindexcom)
- [Chat says osrsindex.com did not accept this client's link](#chat-says-osrsindexcom-did-not-accept-this-clients-link)

**Syncing**
- [My bank is missing or old](#my-bank-is-missing-or-old)
- [My collection log items are missing](#my-collection-log-items-are-missing)
- [A kill count is missing](#a-kill-count-is-missing)
- [An item store is missing](#an-item-store-is-missing)
- [Chat says my account already tracks the most characters it can](#chat-says-my-account-already-tracks-the-most-characters-it-can)
- [The panel says "Not synced at" a time](#the-panel-says-not-synced-at-a-time)
- [Chat says the site refused part of a sync](#chat-says-the-site-refused-part-of-a-sync)

**Walk here**
- [Walk here does nothing](#walk-here-does-nothing)

**Questions**
- [Does it send anything before I link?](#does-it-send-anything-before-i-link)
- [Does unlinking delete my data?](#does-unlinking-delete-my-data)
- [Can I use it on more than one character?](#can-i-use-it-on-more-than-one-character)
- [Can osrsindex.com make the plugin send more?](#can-osrsindexcom-make-the-plugin-send-more)
- [Does it slow the game down?](#does-it-slow-the-game-down)

## Linking

### I approved on the site, but the panel still shows the code

Wait up to about 15 seconds. The plugin collects its link by itself, and sooner when you switch back to RuneLite.
Check that the code on the site matches the one in the panel.

### The panel says the code expired

A code works for 10 minutes. Click **Link with osrsindex.com** for a new one.

### The panel says my account already has 5 linked clients

Revoke a client you no longer use on your [account page](https://osrsindex.com/account), then click **Get a new
code**.

### The panel says osrsindex.com cannot link by code right now

The site did not answer the link request as expected. Try again later, or make a token on your account page and
paste it into **Account token** in the plugin's settings.

### Chat says my token does not look like one from osrsindex.com

A token from osrsindex.com starts with `osrsidx_`. Copy the whole token again from your account page, or clear
**Account token** and link from the panel instead.

### Chat says osrsindex.com did not accept this client's link

The link was revoked, for example on your account page. The plugin has forgotten its token. Link again from the
panel.

## Syncing

### My bank is missing or old

RuneLite can read the bank only while it is open. Open it, and stay logged in until the panel's last sync names
the bank: a bank not yet stored when you log out goes only when you next open it. Check that **Bank** is on in the
settings.

### My collection log items are missing

RuneLite can read a collection log item only while its page is on screen. Open the log and click through each tab,
and the items are sent as you go. The obtained/total count is always right. The items are kept in your RuneLite
profile, so you do this once.

### A kill count is missing

Kill counts come from the game's chat line, such as "Your Vorkath kill count is: 123.". A count is sent after the
game next shows it, usually after your next kill. Check that **Skills, quests and diaries** is on.

### An item store is missing

The looting bag, seed vault, group storage, quiver, costume room, forestry kit and huntsman's kit can be read only
while open or checked. Open or check the store once. Check that **Bank** is on.

### Chat says my account already tracks the most characters it can

An account tracks up to 10 characters, and this one would be the 11th. Nothing is synced for it. To make room,
use **Delete tracker data** on your account page. The plugin tries again every 15 minutes, so it picks up the room
on its own.

### The panel says "Not synced at" a time

The site asked the plugin to wait, for example during maintenance or when busy, and said why. The changes stay
queued and go after the wait, as long as you stay logged in.

If the line says a part "was too large for the site", that part is sent again when it next changes.

### Chat says the site refused part of a sync

The site could not store one part. That part waits until it next changes, and the rest still go. If it keeps
happening, check for a plugin update, and report it on the
[issues page](https://github.com/modhollow/osrs-index-plugin/issues) with the code in brackets.

## Walk here

### Walk here does nothing

Check the panel's last line. See [[The panel|The-panel]] for each line. Then:
- **Shortest Path** must be installed and on. If it was off, chat says so: turn it on, then send the place again.
- **Receive destinations** must be on.
- You must be logged in, and this client linked.
- If the panel says another client is listening, log in again here, or turn **Receive destinations** off and on.
- A place that reaches this client after its expiry time is not routed. Send it again while logged in.

## Questions

### Does it send anything before I link?

No, not until you click **Link with osrsindex.com**. That click sends your character name, to get a link code. Then
the plugin asks every 15 seconds, for up to 10 minutes, whether you approved the code. See
[[What the plugin sends|What-the-plugin-sends]].

### Does unlinking delete my data?

No. Unlinking stops sending and revokes the link. To remove what was sent, use **Delete tracker data** on your
account page. See [[Privacy and deleting your data|Privacy-and-deleting-your-data]].

### Can I use it on more than one character?

Yes. Every character you log in with on a linked client syncs to the same account, up to 10 characters.

### Can osrsindex.com make the plugin send more?

Only progress values. The site can add values to the list, or replace it, within the plugin's exclusions and size
limit. It can also pause parts, adjust waits within limits, and show a notice. It cannot turn on a part you turned
off, and it cannot add any other kind of data. See
[[What osrsindex.com can change|What-the-site-can-change]].

### Does it slow the game down?

It compares the cheap parts every 3 seconds and the progress values every 15 seconds. Quests are read only at login
and when your quest points change. Its requests run in the background, through RuneLite's own HTTP client.
