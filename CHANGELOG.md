# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Usage data, off unless you turn it on: asked once on first run, with a row in Settings to change it. When on, it sends a random install ID, the app's name and version, the device model and Onion version, and which screens you open and for how long. The data passes through Cloudflare; the server keeps the country and not your address. The README's Privacy section says the same.
- An About screen (Settings) with the release, device, Onion version and free memory.
- Glances sources can have a user and password; the password is kept in secrets.enc.
- Cards of machines working hard are tinted orange (75%) or red (90%), and Status lists them first after machines that are down.

### Changed

- A Glances machine's figures are asked for all at once, within 8 seconds in all.
- The disk figure leaves out read-only and loop mounts, which are always full.

## [1.3.1] - 2026-12-07

### Fixed

- An HTTPS error caused by the device's clock being behind now says so, with the date the device thinks it is and how to set the clock (MiniDeck 1.3.3).

## [1.3.0] - 2026-11-28

### Added

- A Glances machine's page lists its five busiest processes, with their CPU and memory, and its containers with their status, CPU and memory.
- A machine that goes down while MiniRack is open says how long ago it was last up, on its card and on its page.

### Changed

- A big Beszel hub's overview shows the row number ("7 / 30") instead of page dots that ran off the screen.
- A machine's page shows L1/R1 only when there is another machine, and names it Servers, so the footer fits with Scroll.
- Sizes of 100 or more drop the decimal ("170 GB / 236 GB"), and a disk's size no longer runs into its percentage.
- A machine the Beszel hub shows as down, paused or pending says so in a sentence.
- A long error on a machine's page is cut with an ellipsis above the footer.
- MiniDeck 1.3.2, with Mozilla's root certificates as of 23 November 2026.

### Fixed

- A Beszel hub that times out or refuses the per-minute stats is asked for them once a minute, not on every refresh. Before, each refresh waited for it and logged in again.

## [1.2.0] - 2026-11-19

### Added

- On the overview, L1 and R1 move a screen of four machines at a time.

### Fixed

- The CPU chart of a Vantage machine no longer starts again after a visit to Settings.
- A Beszel hub left open for days keeps listing its machines: MiniRack logs in again every hour, before the hub's login expires.

## [1.1.1] - 2026-11-12

### Changed

- Reaches the WireGuard and NetBird networks MiniScale 1.2 can join, through its proxy (MiniDeck 1.1.0).

## [1.1.0] - 2026-11-12

### Added

- Settings › Sort machines has Load: the busiest machine first, by its 1-minute load.
- A hot or overloaded machine shows its temperature and load in orange or red, on its card and on its page. Orange from 75 °C or a load of 1 per CPU thread, red from 90 °C or 2.
- When the sources list no machine, the overview says so and that X reads them again, instead of "Reading your servers…".

### Changed

- A machine's page shows X Refresh in the footer.
- The selected machine stays selected after Settings.
- Go 1.27.4 and updated dependencies.

## [1.0.3] - 2026-11-08

### Changed

- An unreadable settings file says to fix or delete settings.json, then open MiniRack again.
- A wrong Glances address says to check that the server runs glances -w.
- A failed save says to check that the card has free space.
- "No recent data" starts with a capital.
- Grey and red small text is easier to read (MiniDeck 1.0.3).

## [1.0.2] - 2026-11-03

### Fixed

- A very long server uptime no longer shows as a wrong or negative number on the device.

## [1.0.1] - 2026-11-02

### Fixed

- The on-screen keyboard now shows how to leave it: B on an empty field goes back, and the footer shows B Back, or MENU Cancel once there is text (MiniDeck 1.0.1).

## [1.0.0] - 2026-11-02

### Added

- The first release: Glances, Beszel and Vantage sources, server cards and a detail page per machine, and settings for °C or °F, sorting the machines and hiding the ones that are down.

[Unreleased]: https://github.com/zakijss/MiniRack/compare/v1.3.1...HEAD
[1.3.1]: https://github.com/zakijss/MiniRack/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/zakijss/MiniRack/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/zakijss/MiniRack/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/zakijss/MiniRack/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/zakijss/MiniRack/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/zakijss/MiniRack/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/zakijss/MiniRack/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/zakijss/MiniRack/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/zakijss/MiniRack/releases/tag/v1.0.0
