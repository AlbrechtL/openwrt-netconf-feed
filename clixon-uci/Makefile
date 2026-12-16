#
# Copyright (C) 2026 Albrecht Lohofener
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
# clixon-uci: NETCONF/RESTCONF for OpenWrt, with UCI as the only source of
# truth. The source is https://github.com/AlbrechtL/clixon-uci.
#
# Development build from a local checkout, uncommitted changes included:
#   $HOME/src/clixon-uci/scripts/openwrt-dev-source.sh .
#   make package/clixon-uci/{clean,compile}
# The script writes the vendor tarball below into dl/ (PKG_HASH is skip
# until the first release).
#
include $(TOPDIR)/rules.mk

PKG_NAME:=clixon-uci
PKG_VERSION:=0.1.0
PKG_RELEASE:=1

# Vendor tarball: the tagged source with vendor/ and .cargo/config.toml, so
# that cargo builds offline. Generated from the tag by
# DownloadMethod/cargo-vendor-github, or by hand with:
#   scripts/gen-cargo-vendor-tarball.sh github AlbrechtL/clixon-uci \
#       v$(PKG_VERSION) clixon-uci $(PKG_VERSION)
PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION)-vendor.tar.zst
PKG_SOURCE_URL:=@OPENWRT
PKG_SOURCE_PROTO:=cargo-vendor-github
PKG_VENDOR_REPO:=AlbrechtL/clixon-uci
PKG_VENDOR_TAG:=v$(PKG_VERSION)
PKG_VENDOR_HASH:=skip
PKG_HASH:=skip

PKG_MAINTAINER:=Albrecht Lohofener <albrechtloh@gmx.de>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

# One plugin is the only Rust code on the device: link std statically
# rather than shipping libstd-rust.
RUST_PREFER_DYNAMIC:=0

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/rust-package.mk

define Package/clixon-uci/Default
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=NETCONF/YANG
  URL:=https://github.com/AlbrechtL/clixon-uci
endef

define Package/clixon-uci
  $(call Package/clixon-uci/Default)
  TITLE:=NETCONF/RESTCONF for UCI (clixon backend plugin)
  DEPENDS:=$(RUST_PKG_DEPENDS) +clixon +libuci
endef

define Package/clixon-uci/description
  A clixon backend plugin that exposes the UCI configuration through
  NETCONF, RESTCONF and a CLI. UCI stays the only source of truth: a
  commit writes UCI and reloads the changed services, and changes made
  with LuCI or uci show up in the datastore. Packages with a YANG module
  of their own (openwrt-network, openwrt-firewall, ...) are typed; every
  other package is reachable through the generic openwrt-uci module.
endef

define Package/clixon-uci/conffiles
/etc/clixon/clixon.xml
endef

define Package/clixon-uci-netconf-ssh
  $(call Package/clixon-uci/Default)
  TITLE:=NETCONF over SSH on port 830 for clixon-uci
  DEPENDS:=+clixon-uci +openssh-server
endef

define Package/clixon-uci-netconf-ssh/description
  Makes openssh-server listen on port 830 with the NETCONF subsystem
  (RFC 6242). dropbear keeps port 22.
endef

define Package/clixon-uci-netconf-ssh/conffiles
/etc/ssh/sshd_config.d/90-clixon-uci-netconf.conf
endef

# libuci links libubox, and the clixon libraries link cligen and OpenSSL.
CARGO_RUSTFLAGS+=-Clink-arg=-Wl,-rpath-link=$(STAGING_DIR)/usr/lib

CARGO_PKG_VARS+= \
	CLIXON_LIB_DIR=$(STAGING_DIR)/usr/lib \
	UCI_DIR=$(STAGING_DIR)/usr

define Build/Compile
	$(call Build/Compile/Cargo/Build,,-p clixon-uci-plugin)
	$(MAKE) -C $(PKG_BUILD_DIR) install \
		DESTDIR=$(PKG_INSTALL_DIR) \
		BUILDDIR=$(PKG_BUILD_DIR)/.openwrt-build \
		PLUGIN=$(PKG_BUILD_DIR)/target/$(RUSTC_TARGET_ARCH)/$(CARGO_PKG_PROFILE)/libclixon_uci_plugin.so \
		PREFIX=/usr \
		SYSCONFDIR=/etc \
		LIBEXECDIR=/usr/libexec \
		LOCALSTATEDIR=/var \
		RUNSTATEDIR=/var/run
endef

define Package/clixon-uci/install
	$(INSTALL_DIR) $(1)/etc/clixon $(1)/etc/init.d $(1)/usr/lib/clixon-uci
	$(INSTALL_CONF) $(PKG_INSTALL_DIR)/etc/clixon/clixon.xml $(1)/etc/clixon/
	$(CP) $(PKG_INSTALL_DIR)/etc/clixon/clixon-uci $(1)/etc/clixon/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/clixon-uci/* $(1)/usr/lib/clixon-uci/
	$(INSTALL_DIR) $(1)/usr/share/clixon-uci
	$(CP) $(PKG_INSTALL_DIR)/usr/share/clixon-uci/yang $(1)/usr/share/clixon-uci/
	$(INSTALL_DIR) $(1)/usr/libexec/clixon-uci
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/libexec/clixon-uci/md5-refresh $(1)/usr/libexec/clixon-uci/
	$(INSTALL_BIN) ./files/clixon-uci.init $(1)/etc/init.d/clixon-uci
endef

define Package/clixon-uci-netconf-ssh/install
	$(INSTALL_DIR) $(1)/etc/ssh/sshd_config.d
	$(INSTALL_CONF) ./files/netconf-ssh.conf $(1)/etc/ssh/sshd_config.d/90-clixon-uci-netconf.conf
endef

$(eval $(call BuildPackage,clixon-uci))
$(eval $(call BuildPackage,clixon-uci-netconf-ssh))
