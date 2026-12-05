---
slug: quibble-peer-to-peer-chat
date: 2026-12-04T10:00
tags:
  - Ecosystem
  - Peer-to-Peer
  - Announcement
  - Community
  - Quibble
excerpt: Quibble is a free-software, peer-to-peer chat app with end-to-end encryption, file sharing, calls and screen sharing. No servers, no accounts, no middleman - just the people in the room.
author:
  - alexjenkins
banner: /content/images/2026/12/quibble-logo.svg
cover: https://blog.dat-ecosystem.org/content/images/2026/12/quibble-banner.jpg
title: "Quibble: Discord-Style Chat Without the Server"
---

Over the summer, our student club kept running into the same gap. We wanted a chat app that felt like Discord - persistent rooms, easy file drops, voice and video, screen sharing - but without a company sitting in the middle of every conversation. Nothing we tried gave us both. So we started building one.

The result is **Quibble**, a free-software, peer-to-peer messenger built by students at Georgia Tech and contributors from around the world. Quibble is a project of the [Georgia Tech LibreTech Collective](https://ltc.cc.gatech.edu), an Apereo Student Member organization. It combines text chat, file and media sharing, voice and video calls, and screen sharing in one app - all end-to-end encrypted, with no central servers, no accounts, and no middleman. Rooms live with the people in them, not on someone else's infrastructure.

Quibble is in active pre-alpha and ready for testers. This post is a tour of what it does, how it works, where we need help, and how we got here.

## What Quibble is

If you have used Discord, Slack, or IRC, the shape will feel familiar. You create a room, share an invite, and talk. The difference is what happens underneath.

- **Text chat** that stays readable to people who join later, because the full room history replicates to them.
- **File and media sharing** with no upload limit imposed by a service. Files are split into blocks and replicated directly between peers.
- **Voice and video calls** with media flowing straight between participants.
- **Screen sharing**, useful for pairing sessions, demos, and study groups.
- **No accounts.** Nothing to sign up for: no email address, no password, no profile stored on someone else's server.
- **No central server.** The only server involved is the one running on your own machine.

End-to-end encryption is not an optional mode or an upgrade. Peers connect over Noise-encrypted links, and room content is encrypted as it travels. There is no server that could read your messages, because there is no server.

## How it works

Quibble is built on the [Dat stack](https://blog.dat-ecosystem.org/from-a-peer-to-peer-data-sharing-project-in-2013-to-a-decentralised-ecosystem/), and most of the design follows from taking peer-to-peer seriously rather than treating it as a sync feature.

**Rooms are multi-writer logs.** Each room is an [Autobase](https://github.com/holepunchto/autobase) backed by [Corestore](https://github.com/holepunchto/corestore) and [Hypercore](https://github.com/holepunchto/hypercore). Every participant can write, and the room's history is replicated across peers. Because the log is replicated rather than fetched from a server, someone who joins a room today still receives the messages sent before they arrived.

**Peers find each other through a DHT.** [Hyperswarm](https://github.com/holepunchto/hyperswarm) handles discovery and connection, built on [HyperDHT](https://github.com/holepunchto/hyperdht) and Noise-encrypted links. There is no rendezvous server holding the room list.

**One connection carries everything.** Chat, file replication, and WebRTC call signaling share a single [Protomux](https://github.com/holepunchto/protomux) pipe. Call media itself flows directly between peers, so a call does not pass through anyone else's machine.

**Files are their own Hypercores.** Uploads are split into 64 KiB blocks stored in separate Hypercores. That keeps large files resumable and independent of the chat log, and it means sharing a file does not bloat the room history.

Quibble runs as a local Node.js process with a browser UI, or as a Rust/Tauri desktop app. It can also ship as a precompiled Hyperdrive package that the [Pear](https://pears.com/) runtime installs from a `dat://` address. Room invites use `pear://quibble/...` links. Whatever the packaging, the server is always local. Nothing about your room depends on infrastructure we operate.

## Where things stand

Quibble is pre-alpha, and we are inviting testers now. Interest has come from well beyond Atlanta, including testers and contributors in the UK, which has been a pleasant surprise for a project that started as a student club.

The refreshed site at [quibble.chat](https://quibble.chat) now walks through the protocol step by step. It also has a status board that separates what is confirmed working from where we need help, so nobody has to guess whether a feature is finished.

Current help-wanted areas:

- Broader IRC-style command compatibility
- Rust/Tauri builds for more devices
- Running Quibble headless in a browser
- Richer URL embeds
- `@everyone` and `@here` broadcasts
- GNU LibreJS tagging
- Room-join edge cases
- Regression tests for calls

The public tracker is [Codeberg issue #12](https://codeberg.org/LTC-GT/Quibble/issues/12). If any of the above sounds like your kind of problem, that is the place to start.

## A community project, not just a codebase

People have asked where the idea came from. It came from not being able to find anything that felt like Discord but was also peer-to-peer and end-to-end encrypted. Once we realized we would have to build it, the next question was what to build it on, and that is where the Dat community came in.

Quibble is now a project in the Dat ecosystem. It has its own channel in the Dat Ecosystem Discord and will be listed alongside the other projects on dat-ecosystem.org.

We met regularly over the summer. As the semester picked up, things slowed down for everyone, and the plan is to get back to monthly development meetings in January. We would rather have more voices in them, and we will share details as January gets closer.

The most valuable part of working with the Dat folks has been the ability to share what we are working on and pick their brains. Serapath, for example, has given us a great deal of advice on the architecture, and our development team at Georgia Tech has done the work of putting that advice into practice. That relationship is the difference between a prototype that stalls and one that ships: the primitives are powerful, but having the people who built them answer questions saves months.

I also had the chance to introduce Quibble and the club on the Cyber Show's [Software Freedom 5](https://cybershow.uk/content/episodes/freedom5/softwarefreedom5.html) episode. It is a good overview of the project in conversation form, and it covers the free-software case for peer-to-peer chat.

## License and contributing

Quibble is licensed **LGPL-3.0-or-later**, and all contributions must be GPL-compatible.

Development lives on Codeberg, not GitHub: [codeberg.org/LTC-GT/Quibble](https://codeberg.org/LTC-GT/Quibble). The stack is TypeScript and Node.js on the Dat primitives, with a browser UI and a Rust/Tauri shell. Local development needs Node.js 22+ and pnpm. Start with `CONTRIBUTING.md` and `INSTALL.md`; `DEVELOPER.md` covers the architecture.

We also have an [AI/LLM contribution policy](https://codeberg.org/LTC-GT/Quibble/src/branch/main/AI_POLICY.md) that contributors are expected to read and agree to before working on Quibble. LLMs may be used as tools, but everything submitted must be human-reviewed and understood. Bot-authored pull requests and issues are closed, and commits must not be co-signed by or attributed to an LLM. A human must be accountable for every line of code in Quibble.

## Get involved

- Try it and tell us what breaks: [quibble.chat](https://quibble.chat)
- Pick something from the [help-wanted list](https://codeberg.org/LTC-GT/Quibble/issues/12)
- Read the [AI policy](https://codeberg.org/LTC-GT/Quibble/src/branch/main/AI_POLICY.md) before you start
- Come to a development meeting when we restart them in January
- Bring a room to your own community and see how it feels

Quibble is our attempt to make chat that belongs to the people having the conversation. We would love your help making it good.

*– [Alex Jenkins, President and founder](https://alexj.io), Georgia Tech LibreTech Collective*

<style>
.image-left {
  float:left;
}
.image {
  width:30%;
  margin-right:10px;
}
.image img {
    display:block;
    width:100%;
}

.post-full-image {
  background-size: 75%;
  background-repeat: no-repeat;
}

@media only screen and (min-width: 1024px) {
  .post-full-image {
    background-size: 50%;
  }
}
</style>

------

## Quibble Links

<div style="display: flex;">
  <div class="image image-left">
    <img src="/content/images/2026/12/quibble-robot.svg" alt="Dat ecosystem robot holding the Quibble logo" style="width: 100%;" />
  </div>

  <div class="grid" style="flex-grow: 1;">
    <div class="name">Website</div>
    <div class="link"><a target="_blank" href="https://quibble.chat">https://quibble.chat</a></div>
    <div class="name">Codeberg</div>
    <div class="link"><a target="_blank" href="https://codeberg.org/LTC-GT/Quibble">https://codeberg.org/LTC-GT/Quibble</a></div>
    <div class="name">Discord</div>
    <div class="link"><a target="_blank" href="https://discord.gg/jukapbdep5">Dat Ecosystem Discord, #quibble</a></div>
    <div class="name">Help wanted</div>
    <div class="link"><a target="_blank" href="https://codeberg.org/LTC-GT/Quibble/issues/12">https://codeberg.org/LTC-GT/Quibble/issues/12</a></div>
  </div>
</div>

------
<div class="about-ecosystem">

### Dat Ecosystem

Quibble is a project in the Dat ecosystem. Donate to support volunteers and our independent work at [Apereo CivicRM](https://apereo.civicrm.org/civicrm/contribute/transact?id=6).

To follow us and learn more, check out:

<div class="grid">
  <div class="name">Webpage</div>
  <div class="link"><a target="_blank" href="https://dat-ecosystem.org/">https://dat-ecosystem.org/</a></div>
  <div class="name">Apereo Foundation</div>
  <div class="link"><a target="_blank" href="https://www.apereo.org/programs/software/dat-ecosystem">https://www.apereo.org/programs/software/dat-ecosystem</a></div>
  <div class="name">Donations</div>
  <div class="link"><a target="_blank" href="https://apereo.civicrm.org/civicrm/contribute/transact?id=6">https://apereo.civicrm.org/civicrm/contribute/transact?id=6</a></div>
  <div class="name">Cabal p2p chat</div>
  <div class="link"><a target="_blank" href="#">cabal://ebdbcf8cd9c704844ca47b88fe7526a3c9f865be998486ca16ae3431e019d0cc?admin=728192b47c8077d34534b20e25693edc1e7ece1ea7054e3bf1ad86434682a4f4</a></div>
  <div class="name">Keet p2p hangout</div>
  <div class="link"><a target="_blank" href="#">punch://jc38t9nr7fasay4nqfxwfaawywfd3y14krnsitj67ymoubiezqdy/ymfwqg59ihu9b7c1fbw147gpubta7g4kj8ximkdy1tu3689b15qbzafzzqxx4dqwcdxfon7fu68hefytnrxztx8uty15whjubs1f9661yry968du9rqeoyeyybycwxwt1wu1qa5f9uwph4h694sc6ubien6fs5js1dqy9ahr6io5hntwsr9mj3tx19higq55dhkqzoy9cpnp8h3w75bqg94hbmpcdoqgba</a></div>
  <div class="name">Mastodon</div>
  <div class="link"><a target="_blank" href="https://fosstodon.org/@dat_ecosystem">https://fosstodon.org/@dat_ecosystem</a></div>
  <div class="name">Matrix</div>
  <div class="link"><a target="_blank" href="https://app.gitter.im/#/room/#datproject_discussions:gitter.im">https://app.gitter.im/#/room/#datproject_discussions:gitter.im</a></div>
  <div class="name">Reddit</div>
  <div class="link"><a target="_blank" href="https://www.reddit.com/r/dat_ecosystem/">https://www.reddit.com/r/dat_ecosystem/</a></div>
  <div class="name">Github</div>
  <div class="link"><a target="_blank" href="https://github.com/dat-ecosystem/">https://github.com/dat-ecosystem/</a></div>
  <div class="name">Twitter/X</div>
  <div class="link"><a target="_blank" href="https://twitter.com/dat_ecosystem">https://twitter.com/dat_ecosystem</a></div>
  <div class="name">Discord</div>
  <div class="link"><a target="_blank" href="https://discord.gg/jukapbdep5">https://discord.gg/jukapbdep5</a></div>
  <div class="name">Youtube</div>
  <div class="link"><a target="_blank" href="https://www.youtube.com/@DatEcosystem">https://www.youtube.com/@DatEcosystem</a></div>
  <div class="name">Bluesky</div>
  <div class="link"><a target="_blank" href="https://bsky.app/profile/dat-ecosystem.bsky.social">https://bsky.app/profile/dat-ecosystem.bsky.social</a></div>
  <div class="name">Nostr</div>
  <div class="link"><a target="_blank" href="#">nprofile1qqst2s4jeu6xyu9wdwdtah2gvc63wr37lcp49txljt7tz4z58x4hwvqnvh6z8</a></div>
</div>
</div>
