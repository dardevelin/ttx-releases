# ttx releases

ttx moves files and folders between your own machines on the local
network, over TLS between paired machines, as one command for people and
for AI agents (MCP). This repository holds its releases only (no source).
Each release is on the [Releases](../../releases) page.

## Installing

- **macOS 11 or later**, Apple silicon and Intel:
  `ttx-VERSION-macos.zip` holds ttx.app, Developer ID signed, notarized
  and stapled, with the `ttx` command in `ttx.app/Contents/MacOS/ttx`.
- **Linux**, x86_64 or aarch64, any distribution: `ttx-VERSION-linux-ARCH.tar.gz`
  holds one static `ttx` binary.
- **Homebrew**: `brew install --cask dardevelin/tap/ttx` (macOS) or
  `brew install dardevelin/tap/ttx` (Linux), from the tap
  [dardevelin/homebrew-tap](https://github.com/dardevelin/homebrew-tap).

Each release's notes say what it does and how to start.

## Checking a release

`SHA256SUMS` lists every file's SHA-256: `shasum -a 256 -c SHA256SUMS`
(or `sha256sum -c SHA256SUMS`) in a folder with the files. On a Mac,
`codesign -dv --verbose=2 ttx.app` shows the signature: identifier
`com.dbrasdasilva.ttx`, team `4B2J377Y8K`.
