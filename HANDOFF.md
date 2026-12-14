# Handoff

Running notes for [weirdnet-device-link](https://github.com/WeirdBrains/weirdnet-device-link), newest first.

## 2026-12-14: v0.5.0 released

- What changed: released v0.5.0 with the release tool from [88de262](https://github.com/WeirdBrains/weirdnet-device-link/commit/88de262fcf3216af7b58077016041daa403e0bbc): release commit [7c1aad3](https://github.com/WeirdBrains/weirdnet-device-link/commit/7c1aad3a1b6aaefef973d2a3a54e854c56f669fa), tag [v0.5.0](https://github.com/WeirdBrains/weirdnet-device-link/releases/tag/v0.5.0), on [crates.io](https://crates.io/crates/weirdnet-device-link/0.5.0) and [docs.rs](https://docs.rs/weirdnet-device-link/0.5.0).
- Checks run: the release tool checks before the commit; CI on the release commit passed (CI run 49356355593, CI run 49356353613).
- Not tested: live networks and devices.
- What's left and next: nothing for this release; the Weirdnet site lists v0.5.0.

## 2026-12-14: weirdnet-net 0.9 (release 0.5.0)

- What changed: weirdnet-net requirement 0.8 → 0.9.0; no code changes were needed. Commit: the one that adds this entry.
- Checks run: `cargo fmt --check`, `cargo clippy --locked --all-targets --all-features -- -D warnings`, `cargo test --locked --all-features` and `cargo test --locked`, against the published weirdnet-net 0.9.0.
- Not tested: live networks and devices.
- What's left and next: release v0.5.0 with the release tool from this commit once CI is green, then update the version on the Weirdnet site.

## 2026-11-22: v0.4.2

- What changed: released the Morph additions that were on main (`offer_scheme`, `is_offer`, `known_relays`, `parse_relays`, `relays_from_env` and `link_node_config`) as [v0.4.2](https://github.com/WeirdBrains/weirdnet-device-link/releases/tag/v0.4.2), published at [crates.io/crates/weirdnet-device-link/0.4.2](https://crates.io/crates/weirdnet-device-link/0.4.2). Michael approved this release.
- Commits: [`01da492`](https://github.com/WeirdBrains/weirdnet-device-link/commit/01da4927b92bf4ac3072790863b9184e36cda88e) (the additions) and [`800ba6d`](https://github.com/WeirdBrains/weirdnet-device-link/commit/800ba6d3de0e7cfcc8d71863b675f1d91bb94913) (`release: v0.4.2`), tagged [v0.4.2](https://github.com/WeirdBrains/weirdnet-device-link/releases/tag/v0.4.2).
- Checks: `cargo fmt --check`, `cargo clippy --locked --all-targets -- -D warnings`, `cargo test --locked` (41 passed, 2 ignored) and `cargo package --locked` before the tag; the release script published the crate.
- Not tested: apps built against 0.4.2 (Morph's pin follows in that repo).
- Left: `Cargo.lock` still resolves `weirdnet-net` 0.8.1 and `weirdnet-keys` 0.1.1, which are yanked; the manifest caret ranges allow later 0.8 and 0.1 patches.
- Next: Morph pins `weirdnet-device-link` 0.4.2.

## 2026-11-22: main, Morph's generic device-link additions (unreleased)

- What changed: the same additions as on [maint/0.3](https://github.com/WeirdBrains/weirdnet-device-link/tree/maint/0.3), ported to main on top of 0.4.1: `offer_scheme`, `is_offer`, `known_relays`, `parse_relays`, `relays_from_env` and `link_node_config`. Additive only; dependency ranges unchanged; main stays publishable.
- Commits: [`01da492`](https://github.com/WeirdBrains/weirdnet-device-link/commit/01da4927b92bf4ac3072790863b9184e36cda88e) (a port of [`6bea8ee`](https://github.com/WeirdBrains/weirdnet-device-link/commit/6bea8ee2ad9ad8f6f4a161cfa9a156c9e0dade19)).
- Checks: cargo fmt --check, clippy --all-targets -D warnings, test (41 passed, 2 ignored), doc with -D warnings and package.
- Not tested: apps built against main.
- Left: not released; a 0.4.2 needs Michael's OK.
- Next: release 0.4.2 if approved.

## 2026-11-21: v0.4.1, public-content patch release

- What changed: v0.4.1 republishes the 0.4 line with the public-content rules applied (Weird Brains LLC as the copyright holder, m3talsmith as the author, no machine details), on top of `3f8aafa`. No code or API changes.
- Commits: `3f8aafa` and the `release: v0.4.1` commit tagged [v0.4.1](https://github.com/WeirdBrains/weirdnet-device-link/releases/tag/v0.4.1).
- Checks: cargo fmt, clippy, test and package; the packaged crate was scanned for private terms before publishing.
- Not tested: nothing beyond the crate's own test suite.
- Left: earlier versions on this line are yanked on [crates.io](https://crates.io/crates/weirdnet-device-link/versions).
- Next: nothing for this release.

