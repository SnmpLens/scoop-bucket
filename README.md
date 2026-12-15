# SnmpLens for Scoop

[![Tests](https://github.com/SnmpLens/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/SnmpLens/scoop-bucket/actions/workflows/ci.yml) [![Install](https://github.com/SnmpLens/scoop-bucket/actions/workflows/install.yml/badge.svg)](https://github.com/SnmpLens/scoop-bucket/actions/workflows/install.yml) [![Excavator](https://github.com/SnmpLens/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/SnmpLens/scoop-bucket/actions/workflows/excavator.yml)

The [Scoop](https://scoop.sh) bucket of [SnmpLens](https://snmplens.com/), a free,
open-source SNMP MIB browser for Windows, macOS and Linux.

```pwsh
scoop bucket add snmplens https://github.com/SnmpLens/scoop-bucket
scoop install snmplens/snmplens
```

Scoop installs the portable build, puts SnmpLens in the Start menu and `snmplens`
on the `PATH` (`snmplens --headless` runs the supervision without a window). Settings,
MIBs and history live in `%APPDATA%\SnmpLens`, not in Scoop's directory, so they
survive `scoop update` and `scoop uninstall`. Update with:

```pwsh
scoop update snmplens
```

The manifest follows every release of
[SnmpLens/SnmpLens](https://github.com/SnmpLens/SnmpLens) within a few hours: the
Excavator workflow reads the latest release and takes each file's SHA-256 from the
release's `SnmpLens-checksums.txt`, which is signed with Ed25519 (see the project's
[security page](https://snmplens.com/security.html)).

Problems with SnmpLens itself belong in the
[main repository's issues](https://github.com/SnmpLens/SnmpLens/issues); this
repository is only the manifest.
