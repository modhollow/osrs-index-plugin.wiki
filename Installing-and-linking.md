# Installing and linking

## What you need

- **RuneLite.**
- **A free osrsindex.com account.** Make one at [osrsindex.com/account](https://osrsindex.com/account) with just
  your email address. The site emails you a code, and the same code creates the account. osrsindex.com lets an
  account track up to 10 characters, with up to 5 RuneLite clients linked to it at once.
- **Optional: the Shortest Path plugin**, from the Plugin Hub, for [[Walk here from the site|Walk-here-from-the-site]].

## Install

1. In RuneLite, open the **Plugin Hub** from the configuration (wrench) panel.
2. Search for **OSRS Index** and click **Install**.
3. RuneLite shows a warning before it installs, because the plugin sends data to osrsindex.com, a website that the
   RuneLite developers do not control or verify. What it sends is in
   [[What the plugin sends|What-the-plugin-sends]], and every request is in
   [[Connections it makes|Connections-it-makes]].

osrsindex.com's compass rose appears in RuneLite's sidebar. That is the **OSRS Index** panel.

## Link this client

![The panel with a link code](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-link-code.png)

1. Log in to the game. Open the **OSRS Index** panel and click **Link with osrsindex.com**.
2. Your browser opens at osrsindex.com, with this client's code already filled in. Sign in, or make an account, if
   you are not already signed in.
3. Check that the page names your character and shows the same code as the panel. Then click **Approve**.
4. Switch back to RuneLite. **The first link takes up to about 15 seconds after you approve.** Chat then says
   "OSRS Index: Linked to your osrsindex.com account.", and syncing starts. After the first sync is stored, chat
   says "OSRS Index: Synced to your osrsindex.com account."

### How the code works

- **Only your click asks for a code.** When you log in and this client is not linked, chat says once: "OSRS Index:
  This client is not linked to osrsindex.com, so nothing is sent. To link it, click Link with osrsindex.com in the
  OSRS Index panel." Nothing goes to osrsindex.com until you click. The click asks for a code, with your character
  name, and opens the approval page.
- **A code works for 10 minutes.** While it waits, the plugin asks the site whether you approved it, every 15
  seconds unless the site asks for another interval (never under 5 seconds). When you switch back to RuneLite it
  asks sooner, but never within 5 seconds of its last request. Its polls keep link requests to 4 in any minute.
- **Get a new code** in the panel makes a new one. So does **Link with osrsindex.com** after a code expired.

### Other ways to link

- **Type the code** at [osrsindex.com/link](https://osrsindex.com/link).
- **Paste a token.** Make one on your account page and paste it into **Account token** in the plugin's settings. A
  token from osrsindex.com starts with `osrsidx_`. The plugin does not send a token without that start, and says so
  in chat.

## More than one character

The link belongs to this RuneLite client, not to one character. Every character you log in with on a linked client
syncs to the same osrsindex.com account, under its own name. Once the account tracks 10 characters, a new one is not
synced: see [[Troubleshooting and FAQ|Troubleshooting]].

## More than one client

Link each RuneLite client on its own. Each linked client counts toward the account's 5.

Two clients can also share one link, for example when the same RuneLite profile runs on two computers. Then only
one of them receives the places you send from the site's map: the one that connected last. See
[[Walk here from the site|Walk-here-from-the-site]].

## Unlink

Click **Unlink this client** in the panel.

- The plugin forgets its token at once, even offline, and sends nothing more.
- It also asks osrsindex.com to revoke the link, once. Then the link stops working anywhere and no longer counts
  toward your account's 5 linked clients.
- Chat says "OSRS Index: Unlinked. Nothing more is sent until you link again. To remove what was sent, use "Delete
  tracker data" on your account page." A second line says whether osrsindex.com confirmed the revoke. If it did not,
  revoke the client on your account page.

Unlinking does not delete what was sent. To remove it, see
[[Privacy and deleting your data|Privacy-and-deleting-your-data]].

You can also revoke a client from your account page on osrsindex.com. The plugin then finds out on its next sync,
forgets its token and says so in chat. Link again from the panel.

## Turn it off or remove it

- **Turning the plugin off** in RuneLite's plugin list stops every request and closes the connection to the site.
  The link stays: turn it back on, and it carries on.
- **Uninstalling** stops it too, but does not revoke the link. Click **Unlink this client** first, or revoke the
  client on your account page.
