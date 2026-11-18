# Encodra Solver

Source-free installers for Encodra Solver. The application runs locally and
keeps account data on your device. No activation key is required.

## Windows

[Download EncodraSolver-Portable-x86_64.exe](https://github.com/samperez10/encodra-solver/releases/latest/download/EncodraSolver-Portable-x86_64.exe)

The portable executable contains the required Python runtime and dependencies.
Run it directly; its private data folder is created beside the executable.

## Ubuntu, Alpine, Orange Pi and Termux

Run the automatic installer:

```sh
curl -fsSL https://github.com/samperez10/encodra-solver/releases/latest/download/install.sh | sh
```

Then start the app with:

```sh
encodra
```

`encodra-solver` is also installed as an alias. The installer detects the
platform and architecture, downloads the matching archive, verifies its SHA-256
checksum, installs runtime dependencies, and adds the command to the system.

Supported builds:

- Windows x86_64 portable EXE
- Ubuntu 22.04 x86_64
- Ubuntu 22.04 aarch64
- Ubuntu 22.04 armhf for Orange Pi
- Ubuntu 24.04 x86_64
- Ubuntu 26.04 x86_64
- Alpine 3.23 x86_64
- Alpine 3.23 aarch64
- Termux aarch64

## Manual downloads

Every archive and executable is available on the
[latest release page](https://github.com/samperez10/encodra-solver/releases/latest).
Each binary has a matching `.sha256` file.

## Release contents

Published packages contain only the compiled program, embedded offline solving
assets, runtime dependencies, installer, notices, checksums and build metadata.
They do not contain the Rust or Python application source, training samples,
saved sessions, account databases or live-run records.

## Updating

Run the automatic installer again to replace the installed version with the
latest verified release:

```sh
curl -fsSL https://github.com/samperez10/encodra-solver/releases/latest/download/install.sh | sh
```
