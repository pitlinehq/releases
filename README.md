# Pitline binaries

Downloads of Pitline, a local daemon with a command line and a web UI for watching and controlling coding agents. The source is not in this repository.

## Install

macOS (Apple silicon, Intel) and Linux (x86_64, aarch64):

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/pitlinehq/releases/releases/latest/download/pitline-installer.sh | sh
pitline install-service
pitline doctor
```

The installer puts `pitline` into `~/.local/bin` and, if your shell does not find it there yet, adds a line to your shell startup files (such as `~/.profile`, `~/.bashrc` and `~/.zshrc`) and tells you to open a new terminal. Set `PITLINE_INSTALL_DIR` for another folder, or `PITLINE_NO_MODIFY_PATH=1` to leave your shell startup files alone.

To update, run the same command again, then `pitline install-service --yes`.

Guide: [pitline.dev/install](https://pitline.dev/install/). What each version contains, its requirements and known limits: see its [release notes](https://github.com/pitlinehq/releases/releases).

## In each release

- `pitline-installer.sh`
- `.tar.gz` archives for Linux (glibc and musl) and macOS, each with LICENSE, NOTICE and THIRD-PARTY-NOTICES
- SHA-256 checksums

## Notes

- The binaries are licensed under Apache-2.0.
- Releases are not signed.
- On a Mac, use the install command. The macOS programs have no Apple Developer ID signature and are not notarized, so macOS blocks a copy downloaded in a browser, also after you unpack the archive. Either run `xattr -d com.apple.quarantine <path to pitline>`, or try to start it once and then choose System Settings → Privacy & Security → Open Anyway.
- Pitline sends nothing to Pitline Inc. Your agents, quota checks and some features you use contact other services; the release notes list them.
