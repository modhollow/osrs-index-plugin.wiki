# Chat messages

The plugin's lines appear in game chat as game messages. Most start with "OSRS Index:". The two lines about places
sent from the site start with "osrsindex.com" instead.

![Chat lines from OSRS Index](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/chat-lines.png)

## Linking

| Message | Meaning |
|---|---|
| OSRS Index: This client is not linked to osrsindex.com, so nothing is sent. To link it, click Link with osrsindex.com in the OSRS Index panel. | Shown once when you log in while not linked, and again after the link was revoked. Not shown while the panel still holds a code from earlier in this RuneLite run. |
| OSRS Index: Approve this client in your browser. The page shows the code *code*. After you approve, linking takes up to about 15 seconds. | You clicked Link, and a code arrived. Approve on the page that opened. |
| OSRS Index: Linked to your osrsindex.com account. | The link was approved, and syncing starts. |
| OSRS Index: That token does not look like one from osrsindex.com/account (it should start with osrsidx_). | The token in **Account token** is not one from osrsindex.com. Nothing is sent with it. |

## Unlinking

| Message | Meaning |
|---|---|
| OSRS Index: Unlinked. Nothing more is sent until you link again. To remove what was sent, use "Delete tracker data" on your account page. | You clicked **Unlink this client**. |
| OSRS Index: osrsindex.com confirmed that this client's link is revoked. | The site revoked the link. |
| OSRS Index: osrsindex.com did not confirm that this client's link is revoked. Revoke this client on your osrsindex.com account page to be sure. | The site answered, but did not say the link is gone. |
| OSRS Index: osrsindex.com could not be reached to revoke this client's link. Revoke this client on your osrsindex.com account page to be sure. | No answer, for example offline. |

## Syncing

| Message | Meaning |
|---|---|
| OSRS Index: Synced to your osrsindex.com account. | The first sync since you logged in was stored. Later syncs are silent: the panel shows them. |
| OSRS Index: The site refused part of a sync (*code*). It will try again when that data changes. | The site could not store part of a sync. That part goes again when it changes. |
| OSRS Index: osrsindex.com did not accept this client's link. Open the OSRS Index panel to link it again. | The link was revoked, for example on your account page. The plugin forgets its token. |
| OSRS Index: Your osrsindex.com account already tracks the most characters it can, so this one was not synced. Delete tracker data at osrsindex.com/account to make room. | The account is full. Shown once each time you log in. The plugin tries again every 15 minutes. |

## Lines from osrsindex.com

| Message | Meaning |
|---|---|
| OSRS Index: *a message from osrsindex.com* | The site explained a refusal or a wait in its own words, or posted a notice. |

- **A refusal's own words** replace the plugin's line for that refusal, in the table above.
- **A wait's own words**, such as for maintenance, appear once for each different message. The panel shows them too.
- **A notice** appears once per notice while the client runs, and only when the site asks for chat. The panel shows
  it at the top.

The site's text is plain: markup in it shows as text, and is never drawn.

## Walk here

| Message | Meaning |
|---|---|
| osrsindex.com: routing to *place* (x, y, plane) with Shortest Path. | A place you sent from the site's map is being routed. |
| osrsindex.com sent *place* (x, y, plane), but Shortest Path is not on. | Install or turn on Shortest Path, then send the place again. |

See [[Walk here from the site|Walk-here-from-the-site]].

## Guides

| Message | Meaning |
|---|---|
| OSRS Index: Routing to *place* (x, y, plane) with Shortest Path. | You clicked **Walk there** on a guide step. |
| OSRS Index: Shortest Path is not on, so the way to *place* (x, y, plane) cannot be drawn. Install or turn it on, then click Walk there again. | **Walk there** needs the Shortest Path plugin. |
| OSRS Index: Asked Quest Helper to show *quest*. If it does not, open the Quest List, right-click *quest* and pick Start Quest Helper. | You clicked **Follow with Quest Helper**. |

See [[Guides|Guides]].
