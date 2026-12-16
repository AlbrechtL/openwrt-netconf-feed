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

`clixon_cli` is a YANG-generated CLI for the same configuration as NETCONF and
RESTCONF. Run it as root on the device:

```text
ssh root@192.168.1.1
root@OpenWrt:~# clixon_cli
OpenWrt(cli)>
```

`?` lists what can follow, and Tab completes, including section names.
`clixon_cli -1 <command>` runs a single command and exits, for scripts.

### Paths

A path is the UCI path written with spaces:
`<package> <section type> <section name> <option> <value>`.
- Packages with a typed YANG module (system, network, firewall, dhcp,
  dropbear, lldpd, rstp, port-mirror) look like this:

  ```text
  system system system1 hostname OpenWrt
  firewall zone zone_lan input ACCEPT
  ```

- Every other package is reached through `uci package`:

  ```text
  uci package luci section main option lang value auto
  ```

Anonymous sections get names at the first start, as `<type>_<name>` or
`<type><n>` (e.g. `system1`, `zone_lan`). These are the same names
`uci show` prints from then on.

### Show

```text
OpenWrt(cli)> show configuration
OpenWrt(cli)> show configuration cli system
system system system1
system system system1 hostname OpenWrt
system system system1 timezone UTC
...
system timeserver ntp
system timeserver ntp enabled 1
...
system timeserver ntp server 0.openwrt.pool.ntp.org
system timeserver ntp server 1.openwrt.pool.ntp.org
...
OpenWrt(cli)> show configuration text network interface lan
interface lan {
   proto static;
   device br-lan;
   ipaddr [
      192.168.1.1
  ]
   netmask 255.255.255.0;
   ip6assign 60;
}
OpenWrt(cli)> show configuration json firewall rule allow_netconf
```

`show configuration` shows the candidate, which is running plus your
uncommitted changes. `xml`, `cli`, `json` and `text` select the format.

### Change

Changes go to the candidate. `commit` writes them to `/etc/config` and runs
`reload_config`, which restarts the services whose configuration changed.

```text
OpenWrt(cli)> set system system system1 hostname sw1
OpenWrt(cli)> show compare
      system system1 {
-        hostname "OpenWrt";
+        hostname "sw1";
      }
OpenWrt(cli)> commit
OpenWrt(cli)> quit
root@OpenWrt:~# uci get system.system1.hostname
sw1
```

A new section, with a list option (`proto`), then removed again:

```text
OpenWrt(cli)> set firewall rule allow_netconf name Allow-NETCONF
OpenWrt(cli)> set firewall rule allow_netconf src wan
OpenWrt(cli)> set firewall rule allow_netconf proto tcp
OpenWrt(cli)> set firewall rule allow_netconf dest_port 830
OpenWrt(cli)> set firewall rule allow_netconf target ACCEPT
OpenWrt(cli)> validate
OpenWrt(cli)> commit
...
OpenWrt(cli)> delete firewall rule allow_netconf
OpenWrt(cli)> commit
```

The resulting UCI:

```text
firewall.allow_netconf=rule
firewall.allow_netconf.name='Allow-NETCONF'
firewall.allow_netconf.src='wan'
firewall.allow_netconf.dest_port='830'
firewall.allow_netconf.proto='tcp'
firewall.allow_netconf.target='ACCEPT'
```

List values are added and removed one at a time:

```text
OpenWrt(cli)> set system timeserver ntp server ntp.example.org
OpenWrt(cli)> delete system timeserver ntp server ntp.example.org
```

A package without a typed module:

```text
OpenWrt(cli)> set uci package luci section main option lang value de
OpenWrt(cli)> commit
```

`discard` drops all uncommitted changes. An invalid value is refused
when you type it:

```text
OpenWrt(cli)> set system system system1 log_size abc
CLI syntax error: "set system system system1 log_size abc": 'abc' is not a number
```

### Confirmed commit

Use a confirmed commit for a change that may cut your access to the device
while its address stays the same, such as bridge ports, VLANs or firewall
rules. The change is applied, and it is rolled back unless you confirm it
with a second `commit` in the same session in time. The default time is
600 s.

For example, removing a port from the LAN bridge (the section of the
`br-lan` device is named `device_br_lan`):

```text
OpenWrt(cli)> delete network device device_br_lan ports lan4
OpenWrt(cli)> commit confirmed 120
# still connected? Then, within 120 s:
OpenWrt(cli)> commit
```

If you were connected through `lan4`, the session hangs, and the port is
back in the bridge after 120 s.

A change of the device's own address cannot be confirmed this way. See
the DHCP example below.

The previous configuration is written back to UCI and applied:
- when the time runs out
- right away, with `commit cancel`
- right away, when the session ends first: you quit `clixon_cli`, or SSH
  gives up on a dead connection

After a rollback the candidate still holds the change. `show compare`
shows it and `discard` drops it.

### Example: LAN address from DHCP instead of 192.168.1.1

This is typical for a switch in a network that has a DHCP server. Change
`lan` to a DHCP client and drop its static address. In the generated CLI,
deleting an option takes its current value.

Also stop the device's own DHCP servers on `lan`, so they do not compete
with the network's. `/etc/config/dhcp` configures two services:
- **dnsmasq** serves DHCPv4. `ignore 1` makes it answer no DHCP on
  `lan`: its init script passes `--no-dhcp-interface`.
- **odhcpd** sends IPv6 router advertisements and serves DHCPv6. It is
  the DHCPv4 server too in images without dnsmasq. For odhcpd, `ignore`
  is only a default: an explicit `ra`, `dhcpv6` or `dhcpv4` mode other
  than `disabled` overrides it. OpenWrt's defaults set all three to
  `server` on a static `lan`, so they are disabled explicitly.

```text
OpenWrt(cli)> set network interface lan proto dhcp
OpenWrt(cli)> delete network interface lan ipaddr 192.168.1.1
OpenWrt(cli)> delete network interface lan netmask 255.255.255.0
OpenWrt(cli)> delete network interface lan ip6assign 60
OpenWrt(cli)> set dhcp dhcp lan ignore 1
OpenWrt(cli)> set dhcp dhcp lan dhcpv4 disabled
OpenWrt(cli)> set dhcp dhcp lan dhcpv6 disabled
OpenWrt(cli)> set dhcp dhcp lan ra disabled
OpenWrt(cli)> show compare
      dhcp lan {
+        ignore 1;
-        dhcpv4 "server";
+        dhcpv4 "disabled";
-        dhcpv6 "server";
+        dhcpv6 "disabled";
-        ra "server";
+        ra "disabled";
      }
      interface lan {
-        proto "static";
+        proto "dhcp";
-        ipaddr [
-           192.168.1.1
-       ]
-        netmask 255.255.255.0;
-        ip6assign 60;
      }
OpenWrt(cli)> commit
```

The resulting UCI:

```text
network.lan=interface
network.lan.device='br-lan'
network.lan.proto='dhcp'
dhcp.lan.ignore='1'
dhcp.lan.dhcpv4='disabled'
dhcp.lan.dhcpv6='disabled'
dhcp.lan.ra='disabled'
```

After `commit` the device leaves 192.168.1.1, and the SSH session hangs.
Find the new address in your DHCP server's lease list, by the device's
MAC address or hostname, and log in there.

Use a plain `commit` here, not `commit confirmed`. The device changes its
address, so you cannot confirm from the old session. From a new session
the CLI cannot confirm either: with clixon 7.8, only the session that
started a confirmed commit can confirm it. Before committing, make sure
you can still reach the device if it gets no address: a DHCP server on the
port, the serial console, or failsafe mode.

To go back to the static address, from the new address:

```text
OpenWrt(cli)> set network interface lan proto static
OpenWrt(cli)> set network interface lan ipaddr 192.168.1.1
OpenWrt(cli)> set network interface lan netmask 255.255.255.0
OpenWrt(cli)> delete dhcp dhcp lan ignore 1
OpenWrt(cli)> set dhcp dhcp lan dhcpv4 server
OpenWrt(cli)> set dhcp dhcp lan dhcpv6 server
OpenWrt(cli)> set dhcp dhcp lan ra server
OpenWrt(cli)> commit
```

### Changes made with LuCI or uci

What LuCI or `uci commit` writes shows up in the CLI right away.
`clixon_cli` neither sees nor commits LuCI's staged, unsaved changes.

If you have uncommitted changes, they are kept on top of the new state.
`commit` is refused if one of them touches something that was also
changed outside (a conflict). `discard` resolves it.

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
