<p align="center"><img src="brand/banner.svg" alt="Daedalus Embedded & IoT" width="100%"></p>

<p align="center">
  <img src="brand/icon-64.png" alt="" width="40" align="middle">&nbsp;
  <b>Daedalus Embedded & IoT</b>: a free, native IDE for firmware in C, C++ and Rust.
</p>

> **Coming in Daedalus 6.0. Not released yet.** 6.0.0 Alpha 1 is being tested; there are no
> downloads until its first release.

Daedalus Embedded & IoT is an IntelliJ-style desktop IDE written in Rust (egui), built from the shared Daedalus
platform, [DaedalusIDEA](https://github.com/MrWizardTB/DaedalusIDEA) (`products/embedded` there). It has
no JVM and no Electron, so it starts fast and stays light. Its language server and tree-sitter
grammars are built in: there is nothing to download or install to get completion, navigation and
diagnostics.

## This repository

It keeps Daedalus Embedded & IoT's releases, so download and update links never change.

- `PLATFORM` names the DaedalusIDEA tag a release builds.
- `brand/` holds the icons, logo and banner.
- Pushing a tag `vX.Y.Z` builds and publishes a release (`.github/workflows/release.yml`).

To build it yourself, clone DaedalusIDEA and run
`scripts/cargo-safe run -p daedalus-app --no-default-features --features edition-embedded`.

## Licence

MIT or Apache-2.0, at your choice.

## Source

Daedalus Embedded & IoT is built from the shared Daedalus platform,
[DaedalusIDEA](https://github.com/MrWizardTB/DaedalusIDEA), together with the
other Daedalus IDEs. This repository holds its releases, brand and README;
the code up to 4.3.1 is in this repository's history (tag `v4.3.1`).

Build it from a DaedalusIDEA checkout:

    cargo run --release -p daedalus-app --no-default-features --features edition-embedded
