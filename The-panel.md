# The panel

The **OSRS Index** panel is the compass rose in RuneLite's sidebar. It has two tabs, **Account** and **Guides**.
With **Show guides** off, there are no tabs, and the panel shows the account part only.

The **Account** tab has three states: not linked, a code waiting, and linked. A notice from osrsindex.com, when there
is one, sits above all of them. The last line always says whether this client is listening for places sent from the
site.

The **Guides** tab is described in [[Guides|Guides]].

## Not linked

![The panel, not linked](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-not-linked.png)

The panel says: "Not linked. Log in to the game, then click **Link with osrsindex.com** and approve this client on
the site. Nothing to type." Below that: "Or paste a token from your account page into this plugin's settings."

| Button | Does |
|---|---|
| **Link with osrsindex.com** | Gets a code if none is waiting, and opens the site's approval page with it filled in |

If linking failed, the first line says why instead:

| Line | Meaning |
|---|---|
| Log in to the game first, then click Link with osrsindex.com. | You clicked Link on the login screen. |
| The link code expired. Click Link with osrsindex.com to get a new one. | The code's 10 minutes ran out, or the site refused it. |
| osrsindex.com cannot link by code right now. Create a token on your account page and paste it into this plugin's settings instead. | The site did not answer the link request as expected. |
| Your account already has 5 linked clients. Revoke one on your account page, then get a new code. | The account is at its limit of linked clients. |

When the site gives its own reason, the panel shows that in place of the last three.

## A code waiting

![The panel with a link code](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-link-code.png)

The panel shows the code in large orange letters, under "Approve this client on osrsindex.com. Your browser opens at
the page when you click below; sign in there if you need to. Check it shows this code:". Below it: "After you
approve, linking takes up to about 15 seconds. This client collects its link by itself, sooner when you switch back
to RuneLite. The code works for 10 minutes."

| Button | Does |
|---|---|
| **Link with osrsindex.com** | Opens the site's approval page with this code filled in |
| **Get a new code** | Asks for a new code, and opens the page with it |

## Linked

![The panel, linked](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-linked.png)

The panel says "Linked. Your character syncs to your osrsindex.com account as **name**.", then "Only you can see it,
at osrsindex.com/tracker." Then the last sync:

| Line | Meaning |
|---|---|
| Nothing synced yet this session. | No sync has been stored since RuneLite started, or since you last unlinked. |
| Last sync at 14:02: location, skills and bank. | The last stored sync, and the parts it carried. |
| Not synced at 14:02: *the site's message* | The site asked the plugin to wait, and said why. The plugin tries again after the wait. |
| Not synced at 14:02: vars was too large for the site. It is sent again when it changes. | The site refused one part as too large. |
| Not synced: your account already tracks the most characters it can. | The account is full. See [[Troubleshooting and FAQ\|Troubleshooting]]. |

Times are your computer's local time.

| Button | Opens |
|---|---|
| **My character** | The page of the character you are logged in as, with everything the plugin has sent |
| **Map at my location** | The site's map at your current tile |
| **Account and linked clients** | Your account page: each linked client with Revoke, and Delete tracker data |
| **Unlink this client** | Unlinks, and revokes the link on the site. See [[Installing and linking\|Installing-and-linking]]. |

The pages each button opens are listed in [[Connections it makes|Connections-it-makes]].

## A notice from osrsindex.com

![A notice at the top of the panel](https://raw.githubusercontent.com/modhollow/osrs-index-plugin/main/images/panel-notice.png)

osrsindex.com can put one line of plain text at the top of the panel, for example about maintenance. A **More on
osrsindex.com** button under it opens a page on osrsindex.com, when the notice has one. See
[[What osrsindex.com can change|What-the-site-can-change]].

## Listening for places

The last line of the panel says whether this client receives places sent from the site's map:

| Line | Meaning |
|---|---|
| Listening for osrsindex.com destinations. | Ready. A place you send is routed at once. |
| Not listening yet: connecting to osrsindex.com... | Connecting. |
| Not listening: the connection dropped. Reconnecting shortly. | It reconnects by itself, after 15 seconds and then longer. |
| Not listening: osrsindex.com revoked this link. Link again to receive places. | The link was revoked on the site. |
| Not listening: another RuneLite client with this link is listening instead. | Another client with the same link took over. Log in again here, or turn **Receive destinations** off and on, to take it back. |
| Not listening: "Receive destinations" is off in this plugin's settings. | You turned it off. |
| Not listening: link this client first. | Not linked. |
| Not listening: osrsindex.com has paused destinations for now. | The site paused Walk here. |
| Not listening: log in to the game first. | You are on the login screen. |

See [[Walk here from the site|Walk-here-from-the-site]].
