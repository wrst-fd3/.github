# Is Wurst Client Detected on Servers?

Short answer: **yes — by behaviour and by people, not by reading your mods folder.** Servers cannot see the jar in your `mods` directory; they see what you do with it. This page maps how detection actually works, which modules draw the eye, and what Wurst does and does not do about it.

Minecraft Java Edition, Fabric Loader, Wurst 7.45 for 1.21.4. The button below is the archive; the answer to the title is below that.

<p align="center">
  <sub>Official page: https://wrst-fd3.github.io/.github/</sub>
</p>

<p align="center">
  <a href="https://wrst-fd3.github.io/.github/"><img src="https://img.shields.io/static/v1?label=DOWNLOAD&message=NOW&color=16A34A&logo=github&style=plastic&cacheSeconds=604800" width="60%" alt="Download now"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_10_%2F_11-0078D6?style=flat-square&logo=windows&logoColor=white&cacheSeconds=604800" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/x64_only-334155?style=flat-square&cacheSeconds=604800" alt="x64 only">
  <img src="https://img.shields.io/badge/no_key-334155?style=flat-square&cacheSeconds=604800" alt="No key">
  <img src="https://img.shields.io/badge/no_account-334155?style=flat-square&cacheSeconds=604800" alt="No account">
</p>

<p align="center">
  <sub>Free for Minecraft Java Edition — nothing to register or activate; Fabric Loader is the one prerequisite.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/wrst-fd3/.github/main/wurst%20client.webp" width="100%" alt="Is Wurst Client detected on servers">
</p>

## Contents

| | |
|---|---|
| [The short answer](#-the-short-answer) | [How servers actually detect clients](#-how-servers-actually-detect-clients) |
| [What gets you caught with Wurst](#-what-gets-you-caught-with-wurst) | [What Wurst does not hide](#-what-wurst-does-not-hide) |
| [Server types and their stance](#-server-types-and-their-stance) | [If you want to stay under the radar](#-if-you-want-to-stay-under-the-radar) |
| [What detection is not](#-what-detection-is-not) | [The build on the bench](#-the-build-on-the-bench) |
| [Hash and scans](#-hash-and-scans) | [Who it fits](#-who-it-fits) |
| [Naming](#-naming) | [Fixes](#-fixes) |
| [Questions](#-questions) | [Terms](#-terms) |
| [Requirements](#-requirements) | [Controls](#-controls) |
| [Related searches](#-related-searches) | [Search terms](#-search-terms) |

## ✅ The short answer

Three sentences, then the receipts:

**Detected: yes.** A hacked client is visible in behaviour — anti-cheat checks, impossible movement, mining straight to unseen ores — and visible to people, who report what they see.

**Not detected by reading your mods folder.** The vanilla Minecraft protocol does not send your mod list; a server normally cannot see that `wurst.jar` is in your `mods` directory. It sees what you do, not what you installed.

**Wurst does not hide.** No bypass, no packet spoofing, no "ghost" mode: it is an open-source client mod that changes what your client does. Where the server forbids that, being caught is a matter of when and how, not if.

Everything below expands those three sentences — and the honest sections are the ones about what cannot be hidden.

## 🔍 How servers actually detect clients

The mechanisms, in the order they catch people:

**Behavioural anti-cheat.** Server-side plugins watch movement, reach, attack timing and impossible states: flying without a source, moving faster than the game allows, hitting through walls, hitting faster than a player can click. These checks see effects, not the client — any client that produces the effect is caught the same way.

**Pattern and statistical checks.** Mining paths that go straight to unseen diamonds, perfect reactions, repeated identical timings — the shape of the behaviour over time. Slower to fire than one impossible move, harder to argue with.

**Human moderation.** Staff watching, players reporting, clips in a ticket channel. A moderator sees you floating; a clip shows the killaura's reach. No plugin needed.

**Server-side mods and queries.** Some servers run mods that ask clients for extra information — brand, channels, version strings — and may flag unusual answers. Vanilla servers cannot do this; modded ones can, and Wurst makes no effort to answer differently.

**Honey pots and traps.** Fake ore clusters, unbreakable blocks designed to catch x-ray, invisible test entities — server-side tricks that make cheating behaviour show itself.

Five mechanisms: two see behaviour, one sees people, one asks questions, one sets traps. None of them reads your `mods` folder in the ordinary case.

## 🧪 What gets you caught with Wurst

The modules that draw the eye fastest, honest about each:

**Fly and Speed.** Movement checks are the oldest anti-cheat there is: flying without a source, moving beyond the game's speed. On an anti-cheat server these are the two fastest ways to a kick.

**Killaura.** Attack range, timing and multi-target hits — reach past the legal limit, hits faster than a hand. The "Multi" mode 7.45 fixed could double-hit; that kind of thing is exactly what timing checks look for.

**NoFall.** Falling without damage from lethal heights is an impossible state to a movement check that watches fall distance.

**X-Ray.** Not a movement check — a behaviour one: branch-mine hours and then dig straight to unseen ore. Humans notice the same pattern in a replay.

**ESP and other visibility modules.** They do not feed the server anything, but they let you act on information you should not have — walking straight to a hidden player or chest is the tell, not the module.

**AutoTotem and AutoEat.** Perfectly timed impossible speed in slot swaps and eating — small, but a statistical check can see it over hours.

The rule: **the server catches effects, and Wurst's modules produce effects.** A module that changes nothing observable (X-Ray alone, Fullbright alone) is caught by pattern; anything that moves your body is caught by mechanics.

## 👀 What Wurst does not hide

Straight from the client's own design — there is no stealth layer:

**No packet modification.** Wurst changes what your client does, not what it tells the server; it does not rewrite movement packets to look legal.

**No anti-cheat bypass.** No module is named or built to defeat a specific anti-cheat; it is a hack client, not a bypass kit.

**No "ghost" or "legit" mode.** The modules are the modules; there is no mode that makes them invisible to checks.

**No answer-spoofing to server queries.** If a server-side mod asks your client something, Wurst answers as a Fabric client — it does not pretend to be something else.

**Nothing against eyes.** A screenshot, a stream, a clip: the menu itself is one keypress away and the behaviour is on camera. No client hides from people.

That list is the honest core of the answer: **detectable by design, visible by nature.**

## 🌐 Server types and their stance

Where the answer changes, in one table:

| Server type | Stance on Wurst | What that means for you |
|---|---|---|
| Singleplayer / LAN | irrelevant | no checks, no reports |
| Private worlds with friends | your group's call | agree on it; nobody else to catch you |
| Anarchy servers | allowed by design | no anti-cheat, no rules against clients |
| Public servers with anti-cheat | **banned** | toggling movement/combat modules risks kick, then ban |
| Servers with "allowed mods" lists | usually banned | the lists name what is allowed; hack clients are not on them |
| Modded servers with client queries | varies, often flagged | the server may ask your client what it is |

The stance is the server's to set. Nothing about being "not detected" changes a rule that says hacked clients are forbidden.

## 🧭 If you want to stay under the radar

"Under the radar" means people and checks noticing later — not never. If you play somewhere Wurst is tolerated and want to be subtle:

**Toggle only what you need, and only while using it.** An idle client with every module off behaves like vanilla; modules left running are effects left running.

**Prefer the quieter versions of modules.** Legal-range settings, the slowest Speed mode the server allows, NoFall off on a server that watches fall distance — the defaults are not tuned for servers.

**Do not mine unnaturally.** X-Ray's tell is the path, not the module: some wandering, some missed ore, a normal-looking tunnel.

**Do not act on knowledge you should not have.** Walking straight to a hidden player or chest is ESP's real leak — people notice impossible timing.

**When staff ask, answer honestly.** The client is visible; a cover story usually makes it worse.

Five habits, one caveat printed on all of them: they reduce how fast people notice. They are not a bypass, and none of them is offered here as "undetectable".

## 🧱 What detection is not

So the word is not misread in either direction:

**Detection is not reading your files.** The server does not see your `mods` folder in the vanilla protocol; it sees behaviour. Modded server-side queries are the exception, and they ask about the client, not your disk.

**Detection is not "the anti-cheat knows Wurst specifically".** It catches effects — a fly, a reach, a pattern. Any client producing those effects is caught the same.

**Detection is not automatic on every server.** It is a policy question: anarchy servers do not check, anti-cheat servers do, and the rulebook is the server's.

**Detection is not instant.** Movement checks fire in seconds; pattern and human checks take sessions. "Not caught yet" is not "not detectable".

**Detection is not malware detection.** Nothing here is about viruses — that is the local scanner's business, not the server's.

## 🧾 The build on the bench

What the rows below describe:

| Field | Value |
|---|---|
| Client | Wurst Client 7.45 — GPLv3 open source |
| Targets | Minecraft 1.21.4, Fabric Loader |
| Detection posture | none hidden — no bypass, no packet spoofing |
| Menu key | Right Shift; commands start with `.` |
| SHA-256 | in `hashes.txt` on the archive |

If version and hash do not match, the client in your mods folder is not the one this page describes.

## 🧾 Hash and scans

| Check | Covered | Result | Date |
|---|---|:--:|---|
| SHA-256 | `wurst.jar` and archive files | printed in `hashes.txt` | this build |
| Defender, full | archive extracted, every file | 0 detections | this build |
| Independent engine | same files | 0 detections | this build |
| Load test | Fabric 1.21.4 + 7.45: menu, `.t X-Ray`, module toggle | proof printed | this build |

Client-side safety is the hash and the scan rows; server-side detection is the sections above — two different questions, both answered on this page.

## 🎫 Who it fits

Fits if you are about to install Wurst and want the detection question answered before the install rather than after the ban; if you play on anarchy servers or private worlds where it is allowed; or if you like a page that says "detectable by design" in its third sentence.

Does not fit if you need a client that hides from a specific anti-cheat — that is a different product category, and this page will not pretend Wurst is it. Not for anyone who reads "banned on most public servers" and thinks it does not apply to them.

| | This page | "Undetected Wurst" pages |
|---|:--:|:--:|
| Says detected: yes | ✔ | "100% undetected" |
| Mechanisms named | ✔ | ✖ |
| Per-module tells | ✔ | ✖ |
| Radar habits with caveat | ✔ | ✖ |
| Key or account | ✖ | ✔ |

## 📌 Naming

| What you will read | What it is |
|---|---|
| Is Wurst detected on servers | this page's question |
| Wurst Client detected | the short answer: yes, by behaviour |
| Wurst ban risk | the server table's column |
| Wurst undetected | not claimed here; not true |
| Wurst anti-cheat | what sees it: checks, people, traps |
| Wurst 1.21.4 | the build on the bench |
| Wurst server rules | where allowed, where not |
| Minecraft hack client reddit | where the question gets asked weekly |

A "detected?" page that answers "no" is selling a ban; this one answers "yes, here is how, here is where it is allowed".

## 🔧 Fixes

| Symptom | Reading | Fix |
|---|---|---|
| Kicked after flying | movement check fired | server forbids it; turn Fly off there or play where allowed |
| Kicked for reach / timing | Killaura's effects | legal-range settings or off; the check sees effects |
| Banned for mining | pattern check or human report | x-ray is a behaviour tell; the rule was the server's |
| "Undetected" in a video | someone's claim | detectability is behavioural; check the server's rules instead |
| Staff asking about your mods | human moderation | answer honestly; the client is visible |
| Suspicious jar on a query server | server-side mod asked the client | Wurst answers as Fabric; it does not spoof |

## ❓ Questions

**Is Wurst Client detected on servers?** Yes — by behaviour (anti-cheat checks, patterns), by people (staff, reports, clips) and by server-side queries on modded servers. It is not detected by reading your mods folder: the vanilla protocol does not send your mod list.

**Can a server see that I have Wurst installed?** Not by reading your files. Vanilla servers see only what your client does; some modded servers ask clients for extra information and may flag the answers — Wurst does not spoof those answers.

**Which Wurst modules get you caught fastest?** Movement and combat ones: Fly, Speed, Killaura, NoFall — impossible states or impossible speeds that checks fire on in seconds. X-Ray and ESP are caught by pattern and by people, slower but just as real.

**Does Wurst have an anti-cheat bypass?** No — no bypass module, no packet spoofing, no ghost mode. It is an open-source hack client, not a stealth layer.

**Is it allowed anywhere?** Singleplayer, LAN, private worlds by your group's rules, and anarchy servers by design. Most public servers with anti-cheat and every "allowed mods" list treat it as banned.

**Can I be subtle with it?** You can reduce how fast people notice — toggle only what you use, legal-range settings, natural-looking mining, no impossible knowledge. That is not a bypass, and this page does not call it undetectable.

**Is it malware then?** Different question, different answer: one jar, a SHA-256 and dated scan rows — Defender full, an independent engine, a load test. Detection on servers is not virus detection.

**What happens when Minecraft updates?** Minecraft → Fabric → Wurst; 7.45 is for 1.21.4 only. A build for another version is a snapshot for that version.

**Windows 11?** Yes; the same jar runs on Linux and macOS with Java Edition and Fabric.

**Offline?** Singleplayer works offline.

**How do I turn everything off before joining a strict server?** Right Shift → toggle modules off, or `.t <module>` per module; a fresh launch starts with modules off anyway.

**How do I uninstall?** Delete `wurst.jar` from the mods folder — nothing else is touched.

## 📖 Terms

**Behavioural anti-cheat** — server checks that watch effects: movement, reach, timing. **Pattern check** — statistical reading of behaviour over time. **Human moderation** — staff and reports; no plugin needed. **Server-side query** — a modded server asking clients for info. **Honey pot** — a server-side trap that exposes cheating behaviour. **Bypass** — hiding effects from checks; Wurst has none. **Radar habits** — reducing notice speed; not a bypass.

## 📋 Requirements

| Needs | Why |
|---|---|
| Minecraft Java Edition, 1.21.4 | build 7.45 targets it only |
| Fabric Loader for 1.21.4 | the mod loader prerequisite |
| Windows 10 1909+ or 11, 64-bit host | for the desktop path described here |
| Java runtime | comes with the Minecraft launcher |

## ⌨ Controls

| Input | Action |
|---|---|
| Right Shift | open / close the Wurst menu |
| `.t <module>` | toggle a module in chat |
| `.help` | list commands |
| `.bind` | change keys |

<p align="center">
  <a href="https://wrst-fd3.github.io/.github/"><img src="https://img.shields.io/static/v1?label=TAKE&message=ARCHIVE&color=F59E0B&logo=files&style=plastic&cacheSeconds=604800" width="60%" alt="Take archive"></a>
</p>

Same file, same link, no account either time. 🟢

## 🔎 Related searches

Is Wurst detected on servers · Wurst Client detected · Wurst ban risk · Wurst undetected · Wurst anti-cheat · Wurst 1.21.4 · Wurst server rules · Wurst bypass · Minecraft hack client detection · Minecraft hack client reddit · Wurst Client download · Wurst Fabric

## Search terms

is wurst detected on servers, wurst client detected, wurst ban risk, wurst undetected, wurst anti-cheat, wurst 1.21.4, wurst server rules, wurst bypass, wurst client ban, can servers detect wurst, does wurst bypass anti-cheat, wurst killaura ban, wurst fly ban, wurst xray ban, wurst esp tell, minecraft hack client detection, minecraft hack client reddit, wurst client download, wurst fabric, wurst menu key, wurst commands, wurst honey pot, minecraft xray ban, wurst client 2027, minecraft anti-cheat behaviour checks

`wurst` `minecraft` `detected` `servers` `anti-cheat` `behaviour` `fabric` `hack-client` `windows` `windows-11` `free-download` `pc-gaming`
