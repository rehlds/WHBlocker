# Changelog

Notable changes to WHBlocker are documented here. This historical reconstruction follows [Keep a Changelog][kac] and preserves the upstream version labels.

A date in a heading is the date on the cited author announcement, not a build date or a GitHub upload date. Undated headings mean the original publication date has not been verified. Attachment dates mark when a named file appeared in the forum; they do not prove first publication, byte-for-byte authenticity, or archival availability. Unless indicated otherwise, change summaries are paraphrased from the [author's changelog][author].

DEV-CS carried WHBlocker as resource #76. The Wayback index records [resource][devcs] and [updates][devcs-updates] captures. Their contents could not be verified, so those captures are recorded as leads, not used as evidence for dates or changes.

## [Unreleased]

No new WHBlocker runtime changes. Repository maintenance does not create an upstream release.

## [1.5.697]

A [community repost][697] attached the ZIP on 2020-05-26; the original publication date is unconfirmed.

### Fixed

- Restored sounds emitted by bots. The surviving update credits Vaqtincha and CHEL74.

## [1.5.696]

A [forum attachment][696zip] was added on 2018-11-06. [Surviving notes][696].

### Fixed

- Corrected a crash. The surviving notes do not identify the trigger.

## [1.5.695]

[Surviving notes][696].

### Changed

- Used the attached entity as the viewpoint when a player's view moves away from their own entity.

### Removed

- Retired an obsolete protection method. The surviving notes do not say why it was retired.

## [1.5.692]

[Author's changelog][author]; the earliest located attachment was added on 2017-04-13.

### Fixed

- Corrected a server crash involving bots.

## [1.5.690]

### Fixed

- Corrected flickering entities, HLTV filtering, and client decal display. Reworked sound-message handling so sounds from third-party code were not dropped.

## [1.5.684]

### Added

- Made the lower bound used in movement prediction configurable.

### Changed

- Improved player movement prediction.

### Fixed

- Corrected a Windows XP crash and other unspecified bugs.

## [1.5.672]

### Changed

- Detected bots automatically and adjusted sound-hook priority so ReAPI and other plugins could also subscribe.

### Fixed

- Corrected visibility through transparent breakables.

### Removed

- Removed the now-unneeded manual bot setting.

## [1.5.668]

### Fixed

- Corrected a parsing error on stock HLDS.

## [1.5.667]

### Fixed

- Corrected the flash and camera handling.

## [1.5.664]

### Added

- Supported ReHLDS API 3.x and ReGameDLL API 5.x.

### Changed

- Improved entity visibility checks and movement prediction; optimized vector routines.

### Fixed

- Corrected entity sound handling and a server crash in Half-Life MiniAG.

### Removed

- Removed the redundant sound-buffer option.

## [1.5.626]

### Fixed

- Corrected a server crash with Metamod 1.19p32.

## [1.5.625]

### Fixed

- Corrected disappearing players in one visibility configuration and a server crash when ESP handling was disabled.

## [1.5.623]

### Added

- Exposed reverse-visibility handling as a setting.

### Fixed

- Corrected a Counter-Strike camera issue and guarded access to game rules on ReGameDLL.

## [1.5.620]

### Fixed

- Corrected critical bugs. The surviving notes do not detail the symptoms or fixes.

## [1.5.612]

### Fixed

- Corrected crashes on plugin unload for Linux 6xxx builds and during exception handling on Windows XP.

## [1.5.607]

### Changed

- Updated the ReHLDS SDK dependency; this version required ReHLDS build 534 or newer.

### Fixed

- Corrected shot decals in Counter-Strike and the Gauss shot effect in Half-Life.

## [1.5.597]

### Fixed

- Completed the entity-visibility implementation so its setting worked as intended.

## [1.5.596]

### Fixed

- Corrected a client-index error.

## [1.5.595]

### Added

- Introduced ReHLDS, Half-Life AG and MiniAG support and a sky-tracing setting.

### Fixed

- Corrected a Half-Life crash when unloading the plugin.

## [1.5.570]

### Changed

- Optimized the plugin and switched the build to Intel's C++ compiler.

### Fixed

- Corrected overly loud sounds, restored compatibility data for Linux 5xxx builds, and fixed a Half-Life crash and Gauss effect.

## [1.5.530]

### Changed

- Reduced processing cost in one visibility mode.

### Fixed

- Corrected disappearing players when that mode was used by spectators.

## [1.5.528]

### Fixed

- Ignored commented configuration lines, correctly loaded the entity rules section, and corrected the HLTV check for a decal configuration.

## [1.5.518]

### Added

- Introduced more entity-visibility options, configuration flags, and first-person spectator handling.

### Changed

- Refactored and optimized the plugin, moved logs next to the module, and improved sound delivery to avoid rare overflows.

### Removed

- Removed obsolete configuration switches, not their underlying functionality.

## [1.5.370]

### Fixed

- Corrected a server crash when a vehicle or platform activated in Counter-Strike and fixed the Egon sound in Half-Life.

## [1.5.326]

### Fixed

- Corrected plugin unloading, entity handling, and server entity lookup. Stopped the Half-Life Egon sound properly.

## [1.5.321]

### Fixed

- Corrected parsing of the Half-Life weapon-barrel configuration.

## [1.5.320]

### Fixed

- Corrected handling while flashed.

## [1.5.302]

### Fixed

- Corrected sound delivery.

## [1.5.300]

### Added

- Made weapon offsets and visibility transitions configurable.

### Changed

- Refactored and optimized player and entity visibility checks.

### Fixed

- Smoothed abrupt disappearance and corrected Gauss and Egon effects in Half-Life.

## [1.5.256]

### Fixed

- Corrected missing bot sounds, duplicate sounds, team and death handling, and game-rule lookup on Linux.

## [1.5.150]

### Fixed

- Corrected entity visibility and field-of-view handling.

## [1.5.129]

### Added

- Introduced bot handling and configurable decals and transparent-object checks.

### Fixed

- Corrected a rare crash, a field-of-view bug, and delayed visibility updates.

## [1.5.94]

### Added

- Supported Windows XP and Windows Server 2003.

## [1.5]

The original ZIP is labeled `1.5`; the [author's changelog][author] calls it `1.5.0`.

### Added

- Introduced HLTV support, live setting changes, and Metamod load/unload support.

### Changed

- Optimized runtime processing.

### Fixed

- Corrected overview rendering, solid-object and entity visibility checks, and missing emitted sounds.

## [1.4.8] - 2014-03-23

[Author announcement][148]; the ZIP added on 2014-04-11 is labeled **Stable**.

### Fixed

- Corrected a read error; the surviving note does not identify what was read.

## [1.4.7] - 2014-03-23

[Author announcement][147]; no matching archive has been verified.

### Added

- Introduced the flash-handling option.

### Fixed

- Corrected an entity-attachment issue.

## [1.4.6]

A user reported running it by 2014-03-23 in the [author thread][147].

### Fixed

- Corrected a crash. The author credited IM_RAM for testing.

## [1.4.5]

### Added

- Made entity filtering configurable.

### Changed

- Reworked sound delivery and accounted for interpolation in player visibility checks.

## [1.4.2] - 2014-03-11

[Author announcement][142]; [contemporary logs][142beta] report **Beta**. The ZIP added on 2014-04-11 is labeled **Mini-Stable**; it has not been shown to be the same binary.

### Added

- Supported Condition Zero and Half-Life.

### Fixed

- Corrected a compatibility problem and guarded plugin-owned entities against removal.

## [1.4.1]

### Changed

- Stopped forcing visibility updates.

### Fixed

- Corrected audio stutter during shooting.

## [1.4]

[Contemporary logs][14beta] report **Beta** by 2014-03-10.

### Changed

- Reworked ESP protection and added visibility checks for transparent objects.

### Fixed

- Corrected sound positioning.

## [1.3.5] - 2014-02-28

[Author announcement][135]; [contemporary logs][135beta] report **Beta**.

### Added

- Logged to the game's `logs/whblocker` directory.

### Changed

- Moved `config.ini` next to the Metamod plugin.

### Fixed

- Corrected minor issues not specified by the author.

## [1.3.3]

### Added

- Supported Linux engine build 6132.

## [1.3]

This is the earliest numbered release in the surviving changelog, not proof that development started here.

### Added

- Published the beta recorded at the start of the surviving author changelog.

[kac]: https://keepachangelog.com/en/1.1.0/
[author]: https://c-s.net.ua/forum/topic59883.html
[697]: https://c-s.net.ua/forum/topic59883s5280.html
[696]: https://cs-developer.com/counter-strike/anti-cheat/308-antichit-15696-whblocker-dlja-cs-16.html
[696zip]: https://c-s.net.ua/ipb.html?act=attach&code=showtopic&tid=59883
[148]: https://c-s.net.ua/forum/topic59883.html?p=566563&view=findpost
[147]: https://c-s.net.ua/forum/topic59883.html?p=566486&view=findpost
[142]: https://c-s.net.ua/forum/topic59883s400.html
[142beta]: https://c-s.net.ua/forum/topic59883s420.html
[14beta]: https://c-s.net.ua/forum/topic59883s380.html
[135]: https://c-s.net.ua/forum/topic59883.html?p=552506&view=findpost
[135beta]: https://c-s.net.ua/forum/topic59883s80.html

[devcs]: https://web.archive.org/web/20231207003413/https://dev-cs.ru/resources/76/
[devcs-updates]: https://web.archive.org/web/20170913174202/http://dev-cs.ru:80/resources/76/updates
