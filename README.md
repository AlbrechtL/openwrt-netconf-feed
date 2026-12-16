# OpenWrt NETCONF/YANG feed

> **Disclaimer:** This project was generated with AI (Claude Code) and
> reviewed only in part. Expect bugs; check the code before you rely on it.

NETCONF, RESTCONF and a YANG CLI for OpenWrt, with UCI as the only
source of truth.

| Package | |
|---|---|
| `cligen` 7.8.0 | CLI generator library of clixon |
| `clixon` 7.8.0 | YANG datastore, backend, NETCONF, RESTCONF (native, HTTP/1), CLI |
| `clixon-uci` | backend plugin, YANG modules and init script of [clixon-uci](https://github.com/AlbrechtL/clixon-uci) |
| `clixon-uci-netconf-ssh` | NETCONF over SSH on port 830 (openssh-server; dropbear keeps 22) |

The packages feed has cligen and clixon 7.7.0. These replace them.

## Use

`feeds.conf`:

```text
src-git netconf https://github.com/AlbrechtL/openwrt-netconf-feed.git
```

Then:

```sh
./scripts/feeds update netconf
# cligen and clixon of the packages feed (7.7.0) make way:
./scripts/feeds uninstall cligen clixon
./scripts/feeds install -p netconf cligen clixon clixon-uci clixon-uci-netconf-ssh
```

clixon-uci is Rust. It needs the Rust toolchain of OpenWrt core
(`include/rust-package.mk`, OpenWrt main since October 2026):
`Advanced configuration options` > `Rust toolchain options`.

## CLI

How to use `clixon_cli` on the device, with examples (change the hostname,
add a firewall rule, confirmed commit, LAN address from DHCP), is in the
[clixon-uci README](https://github.com/AlbrechtL/clixon-uci#cli).

## Build from a local checkout

To build clixon-uci from a local checkout, uncommitted changes included:

```sh
$HOME/src/clixon-uci/scripts/openwrt-dev-source.sh .
make package/clixon-uci/{clean,compile}
```

## License

GPL-2.0-only, see [LICENSE](LICENSE). This covers the package Makefiles
and the files of this feed, not the software they build: each package's
`PKG_LICENSE` names that. Patches under `*/patches/` are under the
license of the software they patch.
