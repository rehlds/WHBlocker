# WHBlocker

[![GoldSrc](https://img.shields.io/badge/engine-GoldSrc-ef8632)](https://developer.valvesoftware.com/wiki/GoldSrc) [![Metamod plugin](https://img.shields.io/badge/loader-Metamod-526bb4)](https://metamod.org/) [![Linux and Windows](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-556d61)](#compatibility) [![Historical archive](https://img.shields.io/badge/status-Historical%20archive-6e7781)](RELEASE-PROVENANCE.md)

**A server-side Metamod plugin for GoldSrc, originally written by s1lent.**

WHBlocker was built to limit the information that wallhacks and ESP overlays can use. It runs on the server, with no separate anti-cheat installation on players' computers. The original documentation covers Counter-Strike 1.6, Counter-Strike: Condition Zero, and Half-Life.

This repository is a **community archive in progress**. It preserves version history, links to original announcements, and adds practical notes for server operators. It is not a new implementation, an upstream repository, or a claim that the original binaries were rebuilt from source.

**[Downloads](https://github.com/wopox1337/WHBlocker/releases)** · **[Changelog](CHANGELOG.md)** · **[Release history & sources](RELEASE-PROVENANCE.md)** · **[Original author thread](https://c-s.net.ua/forum/topic59883.html)** · **[Community resource and settings](https://hlds.run/resources/31/)**

## What the original plugin did

WHBlocker approached wallhacks from the server side: limit what the client learns about players it should not be able to see. s1lent's documentation describes protection against coordinate-based wallhacks and some sound-based ESP, with normal game sounds rather than synthetic footsteps or gunfire. The original discussion also describes limits that vary with the build and game state.

For a server operator, that makes WHBlocker one layer of prevention. It does not scan players' computers, prove that a player cheated, or replace moderation. Expect differences between historical versions; use the notes and configuration bundled with the build you have.

## Compatibility

| Layer | What to check |
| --- | --- |
| Game | The author documents CS 1.6, Condition Zero, and Half-Life. Older releases did not necessarily support all three. |
| Server | Match the engine, game DLL, OS, and architecture to your copy. Historical documentation lists HLDS builds 5758+ (Windows) and 5787+ (Linux), ReHLDS API 3.x, and ReGameDLL API 5.x. These are historical notes, not an all-builds compatibility guarantee. |
| Loader | WHBlocker is a **Metamod** plugin. Register it in Metamod's `plugins.ini`, not AMX Mod X's `plugins.ini`. |
| Configuration | For the layout shown below, keep the supplied `config.ini` beside the plugin. The earliest releases used different filenames or locations; follow the instructions in the same archive. |

The historical numbers above come from the [author thread](https://c-s.net.ua/forum/topic59883.html) and the [later HLDS.run community resource](https://hlds.run/resources/31/). This repository has not run a fresh compatibility matrix against modern server builds.

## Install on a test server

1. Obtain a copy with known provenance. See the [release inventory](RELEASE-PROVENANCE.md) for source references; a version listed there does not imply a downloadable asset in this repository.
2. On a staging server with Metamod already installed, copy the plugin binary and its matching configuration into `<mod>/addons/whblocker/`. For Counter-Strike 1.6, replace `<mod>` with `cstrike`.
3. Add **one** line to `<mod>/addons/metamod/plugins.ini`, using your platform and the filename that actually came in the archive:

   ```ini
   linux addons/whblocker/whblocker_mm_i386.so
   win32 addons\whblocker\whblocker.dll
   ```

4. Restart the test server, run `meta list` in the server console, and confirm WHBlocker reports as running. Verify that a map loads and clients can connect, then check normal play and spectator behaviour before changing production.
5. If the module fails to load, check the exact binary and path, CPU architecture, engine build, and the Metamod log. To roll back, remove or comment out the Metamod entry and restart.

Keep copies of working configurations separately. Do not mix an old binary with settings copied from a newer release without checking the author's notes for that build.

## Selected milestones

| Version | What the record supports |
| --- | --- |
| 1.3 Beta | The earliest version named in the [author's changelog](https://c-s.net.ua/forum/topic59883.html?mode=linear). Its exact announcement date and original archive are still unverified. |
| 1.3.5 | [Announced on 28 February 2014](https://c-s.net.ua/forum/topic59883s80.html). The author moved the configuration next to the module and added a dedicated log directory. |
| 1.4.2 | [Announced on 11 March 2014](https://c-s.net.ua/forum/topic59883s400.html). March logs report a beta; the attachment subsequently listed by the author is labelled Mini-Stable. They are tracked separately. |
| 1.4.7 / 1.4.8 | [Both announced on 23 March 2014](https://c-s.net.ua/forum/topic59883s840.html). The 1.4.8 stable attachment was recorded later, on 11 April. |
| 1.5 | The original changelog records support for HLTV and the ability to load or unload the module without a full server restart, with activation on map change. |
| 1.5.697 | Listed on [HLDS.run](https://hlds.run/resources/31/). A dated mirror survives, but its upload date does not establish when the original version was first published. |

## How this archive records evidence

- **Author announcement:** a dated post by s1lent naming the version. This can establish when a version was publicly announced without proving an attached file's identity.
- **Attachment or mirror:** a file listing or later reupload. Its timestamp is recorded separately from the announcement.
- **Build evidence:** a version string reported in a contemporary log can establish that a specific build was in use. It does not substitute for the original archive or its checksum.

When a date or file cannot be verified, the [inventory](RELEASE-PROVENANCE.md) leaves it unconfirmed. Any future GitHub import will have its own publication timestamp. Proven historical dates belong in the release notes, attributed to their sources. If you have an older archive, keep it unchanged and record where it came from. A contemporaneous announcement, the attachment URL, or a SHA-256 from an original copy is more useful than a renamed mirror.

## Credits and rights

**s1lent** wrote the original plugin. The author also credited Lev, KORD_12.7, and Asmodai for support; quckly and sign92 for contributions; Adidasman and other community testers; and Safety1st for translating the settings documentation. See the [original acknowledgements](https://c-s.net.ua/forum/topic59883.html?mode=linear).

The community archive and its notes are maintained separately from the original project. This README does not grant redistribution rights for original binaries or imply they are open source. Preserve the author's credits and any terms accompanying each artifact.
