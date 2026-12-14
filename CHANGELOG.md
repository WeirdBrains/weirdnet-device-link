# Changelog

All notable changes to weirdnet-device-link are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.5.0] - 2026-12-14

### Changed

- Moves to weirdnet-net 0.9 (from 0.8). The weirdnet-net types in this crate's API are the 0.9 ones, so code that also depends on weirdnet-net needs 0.9 as well.

## [0.4.2] - 2026-11-22

### Added

- `offer_scheme` and `is_offer`: detect and normalize a new device's code across several apps' schemes, for apps that pair with more than one app's codes.
- `known_relays`, `parse_relays`, `relays_from_env` and `link_node_config`: the relay list and node configuration a link node starts with, moved from Morph.

## [0.4.1] - 2026-11-21

### Changed

- Package metadata and docs follow the WeirdBrains public-content rules (Weird Brains LLC as the copyright holder, m3talsmith as the author, no machine details). No code or API changes.

## [0.4.0] - 2026-11-20

### Added

- Service links: `LinkRequest::Credential`, `Credential`, `make_credential`, `Pairing::send_credential`, `Host::take_any`/`HostNode::take_any` and `Received`. A server gets the user's public key, a node certificate and an opaque sync bundle, never the seed.

### Changed

- Link nodes accept requests up to 1 MiB (was 256 KiB), so a credential with a large roster fits.

## [0.3.1] - 2026-11-20

### Changed

- Depends on weirdnet-net `0.8` and weirdnet-keys `0.1` with caret ranges instead of exact pins, so apps can take net 0.8.1 and later 0.8 patches.

## [0.3.0] - 2026-11-19

Releases as 0.3.0 (breaking: codes change).

### Added

- Compact codes: `compact` module with `KNOWN_RELAYS` and `pack_addr`/`unpack_addr`; a circuit through a known relay is one byte.
- Relay reach and status: `reach` (`with_link_limits`, `relay_groups`), `relays` (`RelayProbe`, `RelayState`, `relay_states`), `net_status()` on link nodes.
- `Pairing::send_with` and `session::make_transfer_with` carry sync opt-ins in the transfer.
- `Error::OlderCode` and `Error::NewerCode`, so apps can word version mismatches.
- `local-relay` example for headless checks.
- Fold in Morph's copy

### Changed

- Breaking (wire): offers and invites are compact CBOR arrays, protocol version 2. Older codes say "update" instead of "damaged".
- Offers carry up to three direct addresses (one per host first) and a circuit for each of up to two relays.
- Link nodes run with link-sized request and response limits and a 30 s timeout.

## [0.2.0] - 2026-11-19

### Changed

- Breaking (wire): builds on weirdnet-net 0.8.0, whose requests carry byte fields as CBOR byte strings.
- Breaking (wire): `/weirdnet/link/2` and `/weirdnet/link-invite/2` (were `/1`), so 0.1 and 0.2 devices fail to connect instead of failing to decode. Link both devices on the same version.

## [0.1.0] - 2026-11-16

### Added

- Device linking over a QR offer or invite, a 6-digit code check and a sealed identity transfer, moved from Morph.
- Builds on weirdnet-net 0.4.0.

[Unreleased]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/WeirdBrains/weirdnet-device-link/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/WeirdBrains/weirdnet-device-link/compare/e106620...v0.1.0
