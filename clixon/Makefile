#
# Copyright (C) 2020-2023 Olof Hagsand and Rubicon Communications, LLC(Netgate)
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
# clixon 7.8.0. Overrides clixon 7.7.0 of the packages feed:
#   ./scripts/feeds uninstall clixon && ./scripts/feeds install -p netconf clixon
#
# Differences to the packages feed:
# - native RESTCONF serves HTTP/1 only (no nghttp2), and nothing links curl
# - no init script, clixon.xml or sshd drop-in: an application package
#   (clixon-uci) brings its configuration and starts the daemons
# - no dependency on openssh-server: the NETCONF transport is the
#   application's choice
#
include $(TOPDIR)/rules.mk

PKG_NAME:=clixon
PKG_VERSION:=7.8.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/clicon/$(PKG_NAME)/tar.gz/$(PKG_VERSION)?
PKG_HASH:=e40876959f55b341a3b15435318a0d86ff17f6b02090d3bebf66a281b5b61c52

PKG_MAINTAINER:=Albrecht Lohofener <albrechtloh@gmx.de>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE.md

PKG_FIXUP:=autoreconf
PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/clixon
  SECTION:=utils
  CATEGORY:=Utilities
  URL:=https://www.clicon.org
  TITLE:=YANG-based configuration manager
  DEPENDS:=+cligen +libopenssl
  USERID:=clicon=61:clicon=61
endef

define Package/clixon/description
  Clixon provides a transactional configuration datastore with a CLI,
  NETCONF and RESTCONF generated from YANG. RESTCONF uses the native
  embedded HTTP/1 server.
endef

CONFIGURE_ARGS += \
	--exec-prefix=/usr \
	--with-restconf=native \
	--disable-nghttp2 \
	--with-configfile=/etc/clixon/clixon.xml \
	--with-cligen=$(STAGING_DIR)/usr

CONFIGURE_ARGS:=$(filter-out --disable-dependency-tracking,$(CONFIGURE_ARGS))

# curl is only for clixon's own tests, but configure links it when found.
CONFIGURE_VARS+= \
	INSTALLFLAGS="" \
	ac_cv_header_curl_curl_h=no \
	ac_cv_lib_curl_curl_global_init=no

# scripts/version.sh takes the version, which becomes the soname, from
# "git describe" unless .version exists. The tarball has no .git.
define Build/Prepare
	$(call Build/Prepare/Default)
	echo "$(PKG_VERSION)" > $(PKG_BUILD_DIR)/.version
endef

# configure bakes the build host's paths of these tools into
# clixon_config.h, for the CLI pipe commands and the NETCONF ssh client.
define Build/Configure
	$(call Build/Configure/Default)
	sed -i \
		-e 's|^#define CAT_BIN .*|#define CAT_BIN "/bin/cat"|' \
		-e 's|^#define GREP_BIN .*|#define GREP_BIN "/bin/grep"|' \
		-e 's|^#define TAIL_BIN .*|#define TAIL_BIN "/usr/bin/tail"|' \
		-e 's|^#define WC_BIN .*|#define WC_BIN "/usr/bin/wc"|' \
		-e 's|^#define SSH_BIN .*|#define SSH_BIN "/usr/bin/ssh"|' \
		$(PKG_BUILD_DIR)/include/clixon_config.h
endef

CLIXON_LIBS:=libclixon libclixon_backend libclixon_restconf libclixon_cli

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/clixon $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(foreach l,$(CLIXON_LIBS),$(PKG_INSTALL_DIR)/usr/lib/$(l).so*) $(1)/usr/lib/
endef

define Package/clixon/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/usr/bin $(1)/usr/lib $(1)/usr/share/clixon
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/sbin/clixon_* $(1)/usr/sbin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/clixon_* $(1)/usr/bin/
	$(CP) $(foreach l,$(CLIXON_LIBS),$(PKG_INSTALL_DIR)/usr/lib/$(l).so*) $(1)/usr/lib/
	$(INSTALL_DATA) $(PKG_INSTALL_DIR)/usr/share/clixon/*.yang $(1)/usr/share/clixon/
endef

$(eval $(call BuildPackage,clixon))
