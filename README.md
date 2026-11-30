<p align="center">
  <img src="resources/logo.png" alt="CuIRC" width="128" height="128">
</p>
<p align="center">
  <h1 align="center">CuIRC</h1>
  <p align="center">
    <em>Cui cui cui!</em> — A native IRC client for iPhone, iPad, and Mac.
  </p>
</p>

<p align="center">
  <a href="https://testflight.apple.com/join/VmrhH4bc"><img src="https://img.shields.io/badge/TestFlight-Join%20the%20beta-0D96F6?logo=apple&logoColor=white" alt="Join the TestFlight beta"></a>
  <img src="https://img.shields.io/badge/beta-3-blueviolet" alt="Latest TestFlight beta: beta 3, build 20">
  <img src="https://img.shields.io/badge/IRCv3-every%20ratified%20spec-2ea44f" alt="Every ratified IRCv3 spec">
  <img src="https://img.shields.io/badge/platform-iOS%20%7C%20iPadOS%20%7C%20macOS%2026%2B-lightgrey" alt="Platforms">
  <img src="https://img.shields.io/badge/languages-22-orange" alt="22 languages">
</p>

---

**CuIRC** is a native IRC client for iPhone, iPad, and Mac. The name is a play on how guinea pigs chat (*cui cui cui* 🐹) and, of course, IRC. It's written from scratch in UIKit with Liquid Glass styling and a SwiftNIO networking core, plus the platform touches you'd want on modern Apple devices: a sidebar workspace on iPad and Mac, full iPhone Duo support, Dynamic Island, Live Activities, rich text, Dynamic Type, and localization in 22 languages.

This repo is where CuIRC lives in public. Report bugs, request features, and see what's coming next. The app is a public TestFlight beta, so anyone can join.

## 📲 Join the beta

CuIRC is in open **TestFlight** beta:

### 👉 [testflight.apple.com/join/VmrhH4bc](https://testflight.apple.com/join/VmrhH4bc)

1. Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store.
2. Open the [invite link](https://testflight.apple.com/join/VmrhH4bc) above and tap **Accept**.
3. Tap **Install** and start chatting.

**Requires** iOS 26+, iPadOS 26+, or macOS 26+.

> Beta builds change fast. If something breaks, please tell us, see [Reporting issues](#-reporting-issues--feedback) below.

## 🆕 What's new in Beta 3

Beta 3 is the protocol release: every ratified IRCv3 specification is supported, and the whole IRC layer was audited against RFC 1459, RFC 2812, Modern IRC and IRCv3. It also brings Universal Search across all your servers, full iPhone Duo support, the same chat in several windows, replies, typing indicators and spoilers. The full list is in the [changelog](CHANGELOG.md).

## ✨ Highlights

**One app, every screen**
- Sidebar workspace on iPad and Mac: All Chats, Unread and Mentions destinations, servers grouped underneath, and a chat details inspector beside the conversation.
- Conversations in their own windows, movable between windows, restored after a restart. The same chat can be open in several windows on Mac, iPad, and iPhone Duo.
- Full iPhone Duo support, folded and unfolded, with chat windows tiled on the inner screen.
- Menu bar commands with keyboard shortcuts on iPad and Mac.
- Home as a list or as cards on iPhone, with unread and mention filters.
- **Universal Search**: find chats, people, channels, links and messages across all your servers, connected or not, and filter by server, channel, person or sender.
- Fully native UIKit interface with Liquid Glass styling, full Dynamic Type, and 22 languages.

**Rich, real-time chat**
- Rich text formatting: bold, italic, underline, strikethrough, mono, text and background colors, extended palette and reverse video. Style only the text you select and mix styles in one message.
- Format panel, edit menu and hardware keyboard shortcuts.
- Copy a message as text, rich text or as itself. Drag formatted text in and out of the composer.
- Send options: split or multiline for long messages, with a live preview. CuIRC trims or asks before anything exceeds the server's limits.
- Inline URL previews, image previews with a gallery, and link/chat peek.
- In-chat search with highlighted matches and transcript dimming, steady while messages arrive.
- Replies: swipe to reply, see what a reply answers, and jump to the original.
- Typing indicators, and you choose whether others see yours.
- Spoilers, covered in mist until you reveal them.
- Sent lines confirmed by the server, with Try Again, Edit and Delete for any it doesn't.
- Joins, leaves and nickname changes folded into one line, and netsplits read as netsplits.
- Mention highlighting, and New Messages and Continue Reading to take you back to what you haven't read.
- Per-target unread tracking, timestamps, and a floating date indicator.
- Chat wallpapers with a preview on every device.

**Power features**
- **Location-based profiles**: automatically connect or disconnect from servers based on where you are and what time it is.
- **Location sharing** with Live Activity + Dynamic Island, one-time or recurring.
- **Image upload & editor** (Catbox, ImgBB) with crop, rotate, watermark, adjust, censor, and draw tools.
- **App Lock** with Face ID or Touch ID on iPhone and iPad.

**IRC support**
- Every ratified IRCv3 specification: capabilities, message tags, batches and chat history (see the [matrix below](#-ircv3-capabilities)).
- Audited point by point against RFC 1459, RFC 2812, Modern IRC and IRCv3.
- Sending Pace: lines are paced to each server's limits, so pastes and rejoins don't get you disconnected for flooding.
- Server rules honoured: `CASEMAPPING`, `CHANTYPES`, `STATUSMSG`, `PREFIX`, channel and target limits, and the advertised length limits.
- Each server's IRCd is detected, with channel modes described for 13 kinds of server.
- Authentication via SASL (3.1 and 3.2), NickServ, and ZNC. STS upgrades to TLS, and new servers start on TLS, port 6697. Service and bouncer conversations (for example ZNC `*status`).
- CTCP `VERSION`, `PING`, `TIME` and `CLIENTINFO` answered.
- WHOIS with WHO/WHOX enrichment, channel topic, creation time and website with a topic editor, channel modes, channel discovery, and user lists.
- Moderation tools: kick, ban (with mask helper), ban and invite exceptions, and role management.
- Ignore by nickname or address, slash commands with helpers, and command body splitting.

**Notifications**
- Per-scope rules (global, server, chat) for messages, mentions, and system events.
- Reply directly from a notification, with deep links into the conversation.
- Custom rules that let you define your own keyword and pattern triggers to get notified (and highlight matching messages) beyond plain mentions.

## 🔌 IRCv3 capabilities

CuIRC supports every capability in the [IRCv3 registry](https://ircv3.net/registry) that isn't marked `[draft]` or `[deprecated]`. Supported caps are negotiated automatically on connect (`sasl` only when you've configured authentication). Where a server still offers a spec under its old draft name, CuIRC asks for that one.

> **Draft specs:** now that the ratified set is complete, requests for draft specifications are open. [Request one](../../issues/new/choose) and tell us which servers offer it.

| Capability | Supported |
|---|:---:|
| `account-notify` | ✅ |
| `account-tag` | ✅ |
| `away-notify` | ✅ |
| `batch` | ✅ |
| `cap-notify` | ✅ |
| `chghost` | ✅ |
| `echo-message` | ✅ |
| `extended-join` | ✅ |
| `extended-monitor` | ✅ |
| `invite-notify` | ✅ |
| `labeled-response` | ✅ |
| `message-tags` | ✅ |
| `monitor` | ✅ |
| `multi-prefix` | ✅ |
| `no-implicit-names` | ✅ |
| `sasl` (v3.1 and v3.2) | ✅ |
| `server-time` | ✅ |
| `setname` | ✅ |
| `standard-replies` | ✅ |
| `sts` | ✅ |
| `userhost-in-names` | ✅ |

### Message tags

| Tag | Supported | Requires |
|---|:---:|---|
| `account` | ✅ | `account-tag` |
| `batch` | ✅ | `batch` |
| `bot` | ✅ | `message-tags` |
| `label` | ✅ | `labeled-response` |
| `msgid` | ✅ | `message-tags` |
| `time` | ✅ | `server-time` |
| `+channel-context` | ✅ | `message-tags` |
| `+reply` | ✅ | `message-tags` |
| `+typing` | ✅ | `message-tags` |

### Batch types

| Batch | Supported | Requires |
|---|:---:|---|
| `chathistory` | ✅ | `batch` |
| `labeled-response` | ✅ | `labeled-response` |
| `netjoin` | ✅ | `batch` |
| `netsplit` | ✅ | `batch` |

### Server features (`RPL_ISUPPORT`)

CuIRC reads `CASEMAPPING`, `CHANTYPES`, `STATUSMSG`, `PREFIX`, `CHANMODES`, `MODES`, `EXTBAN`, `EXCEPTS`, `INVEX`, `NETWORK`, `MONITOR`, `WHOX`, `BOT`, `UTF8ONLY`, `CLIENTTAGDENY` and `ACCOUNTEXTBAN`, the `CHANLIMIT`, `MAXCHANNELS`, `MAXLIST`, `TARGMAX` and `MAXTARGETS` limits, and the `NICKLEN`, `CHANNELLEN`, `KEYLEN`, `TOPICLEN`, `KICKLEN`, `AWAYLEN`, `USERLEN`, `HOSTLEN`, `NAMELEN` and `LINELEN` lengths. They're applied to name folding, channel joins and rejoins, message targets, mode lists and outgoing messages.

You can inspect what a server advertised versus what got negotiated from the in-app server capabilities viewer.

## 🗺️ Roadmap

Planned and in-progress work lives in [Issues](../../issues) and [Milestones](../../milestones). A few things on the way:

- Channel mode management UI
- Message history and templates beside the composer
- Chat export & message translation
- Draft IRCv3 specifications, as you request them (see the [matrix above](#-ircv3-capabilities))
- **Longer term:** ZNC push plugin, DCC, iCloud Sync

## 🐛 Reporting issues & feedback

Found a bug or have an idea? This is the place.

- **[Report a bug](../../issues/new/choose)**: include your device, OS version, and steps to reproduce.
- **[Request a feature](../../issues/new/choose)**: tell us what you're trying to do.
- **[Discussions](../../discussions)** for questions, ideas, and general chat.

A quick search of [existing issues](../../issues) first helps avoid duplicates.

## 🔒 Privacy

Your data stays on your device.

- **No account, no tracking.** CuIRC has no backend of its own; it talks directly to the IRC servers you configure.
- **Location** is only used for the features you turn on (location-based profiles, location sharing), and only while they're enabled.
- **Images** upload only when you choose to, to the third-party host you pick (Catbox or ImgBB).
- **Typing indicators** are only sent when you turn them on.
- **App Lock** keeps the app behind Face ID or Touch ID on iPhone and iPad.
- Servers, credentials, and history are stored locally on your device.

## 🙌 Credits

CuIRC's IRC core uses code from the open-source [swift-nio-irc](https://github.com/SwiftNIOExtras/swift-nio-irc) and [swift-nio-irc-client](https://github.com/NozeIO/swift-nio-irc-client) (Apache 2.0), built on Apple's [SwiftNIO](https://github.com/apple/swift-nio). Full third-party acknowledgements are available in the app's Settings.

## License

CuIRC is proprietary software, free to use during the beta. The source code is not open. Third-party components retain their original licenses (see in-app acknowledgements).

---

<p align="center">
  Made with 🧡 and a lot of <em>cui cui cui</em> and <em>prrrrr</em>.
</p>
