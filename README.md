# user-group-presentations

Slide decks from the DIDComm user group, published with GitHub Pages at
<https://wyvrn-cloud.github.io/user-group-presentations/>.

Each deck lives in its own directory as an `index.html`. The root
`index.html` is the landing page that lists them; add a deck there to make
it discoverable. Decks that aren't listed are still reachable by URL.

## Presentation order

Each talk is framed as "here's a way to approach the problem", built on the
DIDComm Messaging spec, its extensions, and the protocols already in the
[didcomm.org registry](https://didcomm.org). Where wyvrn comes up, it is an
experiment, not the subject.

| # | Deck | Status | Why this position |
|---|------|--------|-------------------|
| 1 | [DIDComm for People](identity-vs-device-dids/) | Listed | Identity DID, Device DID: per-device keys for one identity. |
| 2 | [Catching Up a New Device](catching-up-a-new-device/) | Draft | Direct follow-on: what a newly enrolled device sees. |
| 3 | [Group Conversations on a Pairwise Protocol](group-conversations/) | Draft | Builds on the roster and fan-out ideas from 1–2; compares `group-chat/1.0` and `rooms/1.0`. |
| 4 | [Rich Messages](rich-messages/) | Draft | Replies, reactions, edits, formatting: what `basicmessage/2.0` leaves out. |
| 5 | [What a Mediator Actually Does](what-a-mediator-does/) | Draft | Routing foundations that 6–10 lean on. |
| 6 | [Sharing and Storing Files](sharing-and-storing-files/) | Draft | `media-sharing/1.0`, then `vaults/1.0` and `swarm/1.0` for storage. |
| 7 | [DIDComm over Bluetooth](didcomm-over-bluetooth/) | Draft | Local first, mediator as fallback; compares with `mesh/1.0`. |
| 8 | [DIDComm in CBOR?](didcomm-in-cbor/) | **Next up** · listed | Encoding size, with measured JSON vs CBOR sizes per hop; motivated by 7's small packets. Tracks the open didcomm-messaging#463 proposal. |
| 9 | [DIDComm on Small Devices](didcomm-on-small-devices/) | Draft | IoT; pulls together 5, 7 and 8. |
| 10 | [DIDComm Without a Network](didcomm-without-a-network/) | Draft | Supply chain and offline transports. |
| 11 | [Beyond Messages: Streaming and Broadcast](streaming-and-broadcast/) | Draft | Mostly open questions; `webrtc/1.0` covers calls. |
| 12 | [DIDComm and Post-Quantum Crypto](post-quantum-didcomm/) | Draft | Cross-cutting; touches everything above. Compares with `pq-bridge/1.0`. |
| 13 | [How Much Should a Push Know?](push-notifications/) | Draft | Direct follow-on to 5's own closing open question; `push-notifications-fcm/1.0` (RFC 0734) and a proposed encrypted `push` message for the routing protocol. |
| 14 | [Public Addresses with did:web/vh](public-addresses/) | Draft | Hosted `did:webvh`: a short, stable public address for an agent that can't host a file, and `did-hosting/1.0` for reserving and publishing one. Builds on 1. |
| 15 | [Prototyping with workflow/1.0](workflow-prototyping/) | Draft | Using `workflow/1.0` to try a DIDComm feature with only the service changing: a generic Coordinator app, templates as the prototype, and what the spec leaves open. |

Draft decks arrive as their own pull requests, and their links above work
once each one is merged.

The landing page lists the decks that are out of draft (1 and 8). The rest
are there too, but hidden: on a touchscreen, tap an empty part of the page 8 times in quick
succession (mouse clicks don't count), or enter
the Konami code (↑ ↑ ↓ ↓ ← → ← → B A). Do the same again to hide them. Only
decks that are actually published appear, so drafts whose PRs aren't merged
yet stay out of the list.

`where-wyvrn-chat-stands/` is an older deck outside the presentation order.
It sits at the bottom of the hidden list on the landing page.

## Layout

- `identity-vs-device-dids/` and `where-wyvrn-chat-stands/` are fully
  self-contained (reveal.js core CSS inlined), so they also work when
  published as standalone artifacts.
- The drafts share `assets/deck.css` for their theme and load reveal.js
  6.0.2 (including its speaker-notes plugin) from jsDelivr. Press **S** in a
  draft to open speaker notes; they hold the spec citations for each slide.

## Publishing

`.github/workflows/pages.yml` deploys the repository as-is on every push to
`master`. One-time setup: in the repository's **Settings → Pages**, set
**Source** to **GitHub Actions**.
