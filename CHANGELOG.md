# Changelog

## Beta 3 (2026-11, build 20)

The protocol release. Every ratified IRCv3 specification is supported, and the whole IRC layer was audited.

### IRCv3
- All ratified IRCv3 specifications are now supported.
- New capabilities: `echo-message`, `sts`, SASL 3.2.
- New tags: `+reply`, `+typing`, `+channel-context`.
- Batch types: `netsplit`, `netjoin`.

### The IRC audit
The whole IRC layer was audited point by point against RFC 1459, RFC 2812, Modern IRC and IRCv3, 1,060 points in all.
- Sending Pace: lines are paced to each server's limits, so pastes and rejoins don't get you disconnected for flooding. Unsent messages can be stopped.
- Faster rejoin, in your chat list's order, stopping at the server's channel limit.
- Registration failures say what happened instead of retrying, and server errors and kills are shown.
- CTCP `VERSION`, `PING`, `TIME` and `CLIENTINFO` are answered, and queries no longer open chats.
- Each server's IRCd is detected, with channel modes described for 13 kinds of server.
- Ban and invite exceptions, and how full the ban list is.

### Chat
- Replies: reply to a message, see what a reply answers, and jump to the original.
- The server confirms your sent lines. Anything it doesn't is marked, with Try Again, Edit and Delete.
- See who's typing, and choose whether others see you (Settings > Chat > Typing Indicators).
- Spoilers: write them from the edit menu or with Cmd-Shift-P. Hidden text is covered in mist until you reveal it.
- New Messages and Continue Reading take you back to what you haven't read.
- Joins, leaves and nickname changes fold into one line. Netsplits read as netsplits.
- Shared images and locations land in your draft as cards, and links preview as you write.
- The title shows members, presence or when someone was last seen.
- Channel names are links, invitations ask before you join, and `irc://` links open CuIRC.
- Hardware keyboards: arrows, Tab and Esc drive the composer's helpers.

### Universal Search
- Find chats, people, channels, links and messages across all your servers, connected or not.
- Narrow it to one kind, or filter by server, channel, person or sender.
- Join channels and add people from the results. Long-press any result for its menu and a preview.
- Recent searches, with a switch in Settings > Search.

### iPhone Duo
- Full support, folded and unfolded: the layout adapts to each pose, so it never gets in your way.
- Chat windows on the inner screen, tiled beside the one you came from.

### Windows
- The same chat can be open in several windows on iPad and iPhone Duo. Double-tap a chat to open its window.

### Servers
- New servers start on TLS, port 6697.
- SASL and connection failures say what went wrong.

### Good to know
- Return now sends from a hardware keyboard. Shift-Return starts a new line.
- Sharing an image or a one-time location no longer sends by itself.

### Fixes
- A crash while messages arrived.
- `/me` lines showing as "ACTION".
- The channel list not loading on large networks.
- Joining while offline now waits for the connection.
- A notification tapped while the app was closed now keeps its chat open.
- A crash opening a chat from Home on iPhone.

## Beta 2 rev 2 (2026-09, build 16)

A re-release of Beta 2 with these fixes.

- Nickname no longer stays stale after changing it on a disconnected server.
- Auto-Connect on Launch connects at launch on iPhone too, without visiting Servers first.
- Servers with credentials can be saved on macOS.
- Settings sidebar in multi-column layouts follows platform design.
- Fresh relative times say "now" instead of "in 0 seconds".

## Beta 2 (2026-09, build 11)

The workspace release. CuIRC is now one app that fits each screen.

### iPad and Mac
- Sidebar workspace with All Chats, Unread and Mentions destinations and servers grouped underneath.
- Chat details inspector beside the conversation, with channel info and a topic editor.
- Conversations in their own windows, movable between windows.
- Window restoration after a restart or a system termination.
- Server reordering from the sidebar.
- Menu bar commands with keyboard shortcuts on iPad and Mac for joining, direct chats, search, sharing and message formatting.
- Mac: immersive surfaces (gallery, editor) presented as panels.

### iPhone
- Home as a list or as cards, with live nicknames in server rows.
- Unread and Mentions filters in the chat list, with reordering under a filter.

### Everywhere
- In-chat search rebuilt: matches highlighted with glass, transcript dimming, and no pull to the bottom while messages arrive.
- A trackpad swipe over the composer reveals search.
- First-launch tour and an About screen.
- Chat wallpaper preview on every device.
- Server colour strip in the server form.
- Redesigned, frost-unified App Lock screen on iPhone and iPad.
- Send preview fills the sheet with matching margins.
- Native bar subtitles, pop-up indicators on selectors, one icon per image provider.
- Clear and Delete in chat options.

### Formatting and sending
- Per-selection styles: bold, italics, underline, strikethrough, mono, text and background colours.
- Several styles in one message.
- Format panel, edit menu and hardware keyboard shortcuts.
- Extended colour palette and reverse video.
- Formatting kept intact across outgoing message splits.
- Undoable composer edits (paste, formatting, completions).
- Copy a message as plain text, rich text or as itself.
- Formatted paste into the composer. Drag formatted selections out of the transcript and composer.
- Send options with app-wide sending policies (split or multiline, line length) and a live preview.
- Outgoing messages split to fit the server's line budget.
- Outbound admission: every command and message is checked against the server's limits before it leaves. Trim, edit or send anyway.
- Command body splitting for `/msg`, `/notice`, `/me` and the console, with confirmation for long commands.
- `/notice` takes a message the way every other command does.
- Quick replies follow the sending policies.

### Channels and people
- Channel topic with setter and date, creation time and website. Set or clear the topic.
- Channel info and modes cached past part, kick and disconnect.
- Ignore people by address, not only by nickname.
- WHO/WHOX identity enrichment for joined channels and stored direct messages, with a persistent identity cache.
- Shared user and channel menus, and a user info sheet that arrives whole.
- Channel user count in the title.
- Service and bouncer conversations (for example ZNC `*status`).
- Conversation history survives a change of spelling.

### IRCv3
- New capabilities: `batch`, `extended-join`, `extended-monitor`, `labeled-response`, `monitor`, `no-implicit-names`, `standard-replies`.
- New tags: `batch`, `bot`, `label`, `msgid`.
- Batch types: `chathistory`, `labeled-response`.
- Bot identity badges.
- Command responses routed to the chat that issued them.
- Server capabilities viewer covers CAP and ISUPPORT.

### Server rules
- Name folding by the server's `CASEMAPPING`, with a persistence migration.
- Channel commands, joins and message targets read under the server's `CHANTYPES`, `STATUSMSG` and `PREFIX`.
- Unadvertised channel prefixes confirmed before joining. Custom channel types supported.
- Advertised length limits honoured: `NICKLEN`, `CHANNELLEN`, `KEYLEN`, `TOPICLEN`, `KICKLEN`, `AWAYLEN`, `USERLEN`, `HOSTLEN`, `NAMELEN`, `LINELEN`.
- Standard replies and join denials answer only their own request.

### Notifications
- Banners show what the message says.
- Mentions decided by what the row recorded.
- Notification Center stays in step with the app.
- Rows recovered from disk are no longer announced as new.
- Orphaned notification conversations summon a main window.

### Fixes
- A cancelled back gesture no longer orphans the chat it lands on.
- Messages from names no user could register are no longer lost.
- A reversed source prefix no longer crashes the client.
- A bare dotted ban mask is read as a host.
- Channels the server considers legal are no longer discarded.
- The join bootstrap burst stays out of the transcript.
- A WHOIS that will never be answered says so.
- Date pill churn while scrolling calmed.
- Wire parser fuzzed against hostile input and checked against the community conformance vectors.

## Beta 1 (2026-07)

Initial public TestFlight release.
