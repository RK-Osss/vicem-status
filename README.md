<p align="center">
  <img src="assets/banner.svg" alt="ViceM — Lua-scripted multiplayer, built for the next generation." width="100%">
</p>

<h1 align="center">ViceM — project status</h1>

<p align="center">
  <b>What FiveM is to GTA V, ViceM aims to be for GTA VI:</b> a dedicated server, a Lua resource system and an
  in-game client, with gameplay written as scripts.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-pre--alpha-orange" alt="Status: pre-alpha">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/build-in%20development-yellow" alt="In development">
</p>

<p align="center">
  <a href="#the-short-version">Short version</a> ·
  <a href="#where-it-stands">Status</a> ·
  <a href="#recent-progress">Progress</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#legal">Legal</a>
</p>

> [!NOTE]
> **This repository is a public status page, not the source code.** The code lives in a private repository, so
> nothing here is buildable — this page exists so people can follow what the project is and how far it has got.
> Use **Watch** to get notified when the status changes, or open an issue to say hello or share ideas.

## The short version

In plain words, what we already have:

- ✅ **You can play with friends.** Two people join the same world, see each other walking around, chat
  and drive. It works today, in a rough pre-alpha way.
- ✅ **You run your own server.** One small program, on your PC or on a rented server. No company, no
  accounts, no permission from anyone.
- ✅ **You change how it plays by editing simple scripts.** Gameplay is written in Lua files: commands,
  events, logic. Edit a file, restart, done.
- ✅ **Other players show up as characters with name tags.** You see them move, talk and get in cars.
- ✅ **Chat, spawn, teleport, cars.** Press T to talk; commands like `/car` and `/tp` work.
- ✅ **Scripts can control the game itself.** Spawn peds and cars, teleport, fill or empty the streets —
  scripts call the game's own functions through a bridge.
- ✅ **A launcher app** installs everything and lets you create or join servers with a button.
- ✅ **Your game stays yours.** ViceM includes zero game files. You need your own copy of GTA VI.
- ✅ **Free to follow, no strings.** This status page is public; the source code is private for now.

Still being built (not there yet): smooth movement at long distance, vehicle sync between players, a fully
empty freeroam world with no story mode, and safe internet play for strangers.

## What is ViceM?

ViceM is an independent multiplayer framework for GTA VI, in the spirit of FiveM for GTA V:

- **A dedicated server** — one small executable, Lua 5.4 resources, net events, an SQLite database API for
  scripts, and a watchdog that keeps a runaway script from taking the server down.
- **Gameplay as scripts** — resources are folders of Lua: server and client halves, commands, events,
  threads, exports. What the game can do is exposed to scripts through a native bridge.
- **An in-game client** — players join from inside the game, see each other as characters with name tags,
  walk around, chat and drive. The multiplayer model is classic: every client runs its own world and the
  server relays player state (the SA-MP approach), because there is no shared simulation to reuse.
- **A launcher** — install, local server list and public server list in one desktop app.

**No game files, keys or assets — ever.** ViceM requires your own """"""""legitimate"""""""" copy of the game; it ships
plugins, never content.

## Where it stands

Pre-alpha. The server, scripting and launcher are production-shaped; the in-game layer runs today on
third-party modding setups and is under heavy construction.

**Works today**

- Server: handshake, player slots, tick loop, heartbeat, rate limiting, bans, HTTP status endpoints.
- Protocol: JSON control + binary state, 64-bit per-player model keys.
- Scripting: Lua 5.4 with threads, local/net events both ways, commands, exports, convars, JSON, SQLite.
- In-game: players connect from the game and see each other as characters with name tags and walking
  movement; chat, spawn, death/respawn, teleport, per-player model selection.
- Native bridge: scripts call the game's own natives (spawn peds and vehicles, teleport, set health,
  world density) through the in-game layer.
- Core resources, launcher and public server list.

**Partial (known, being worked on)**

- Movement uses walk-tasks; a buffered interpolation layer is next.
- Vehicles spawn and drive locally; owner-driven sync with passengers is not there yet.
- World population control applies but respawns leak — a proper spawn gate is in progress.
- Story mode suppression is partial; making freeroam total (no intro, no missions) is an explicit goal.

**Not yet**

- Hardened public internet play (server-authoritative validation, anti-teleport).
- UDP transport (WebSocket over TCP for now).
- Permissions/ACL beyond a simple allow-list.

## Recent progress

- **December 2026** — in-game verification of the per-player model chain (each player keeps their own
  character model, byte-exact), native bridge hardening, world density control with per-tick re-application,
  and the first version of a boot gate that blocks story scripts at spawn time instead of killing them late.
- **November 2026** — protocol v2 with 64-bit model keys, launcher, public server list, bans, native
  database expansion, README rewritten against the real state of the project.
- **Before that** — dedicated server, resource system, Lua runtime, headless client for tests and bots.

## Roadmap

- [ ] Buffered interpolation for remote players (smooth movement at any distance)
- [ ] Vehicle sync: owner-driven vehicles, passengers, enter/exit events
- [ ] World population: stop respawns for real
- [ ] Freeroam total: no story intro, no mission markers
- [ ] Two-player LAN validation, then VPS and public-list hardening
- [ ] Server-authoritative validation and anti-teleport limits
- [ ] UDP transport
- [ ] ACL / permissions, state bags
- [ ] Resource hot-reload, web admin panel

No dates. Items land when they work and are verified in game.

## FAQ

### Can I play GTA 6 multiplayer with ViceM today?

With your own copy of the game and a compatible modding setup: locally or over LAN, in pre-alpha shape —
players join from inside the game, see each other, chat and drive. What does not exist yet is a public,
hardened internet server.

### Do I need to own GTA VI?

Not to read this, follow the project or work on the server and scripting code — that part runs standalone
with headless test clients. The in-game layer requires your own copy of the game. ViceM will never ship
game files.

### Is ViceM affiliated with Rockstar Games, Take-Two or Cfx.re / FiveM?

No. ViceM is a separate project with its own code, inspired by the developer experience of FiveM. Grand
Theft Auto, GTA, Rockstar Games, Take-Two and FiveM are trademarks of their respective owners and are used
here only to describe what this project is and is not.

### Will the source code be open?

The status page is public; the source is private for now. If and when that changes, it will be announced
here.

### How can I follow or help?

**Watch** this repo for status updates, or open an issue — feedback, bug reports from your own tests, and
ideas are welcome. If you write code, networking and scripting work needs no game at all to develop.

## Legal

- This repository contains no game code, game files, keys or assets, and contributions that include any
  will be rejected.
- ViceM requires a legitimate copy of the game and never distributes one.
- The in-game components are ordinary plugins loaded by third-party modding tools next to your own copy
  of the game.
- GTA, Grand Theft Auto, Rockstar Games, Take-Two, FiveM and related names are trademarks of their
  respective owners.
