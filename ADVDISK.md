# ADVDisk

ADVDisk is a modified build of [RustDesk](https://github.com/rustdesk/rustdesk) 1.5.5,
distributed under the same licence (AGPL-3.0, see `LICENCE`). All credit for the
remote-desktop engine goes to the RustDesk authors.

## Changes from upstream RustDesk 1.5.5

- Application name changed to **ADVDisk** (window title, Windows metadata, Android label, 2FA issuer).
- New application icons (Windows, Android, in-app logo).
- Android application id changed to `net.advcode.advdisk`.
- Default ID/relay server changed to `advcode.net` with its public key (`libs/hbb_common/src/config.rs`).
- `libs/hbb_common` is vendored in-tree instead of being a git submodule.
- CI trimmed to Windows x64 and Android (arm64, armv7): `.github/workflows/advdisk-build.yml`.
