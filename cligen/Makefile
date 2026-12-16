#
# Copyright (C) 2020-2023 Olof Hagsand and Rubicon Communications, LLC(Netgate)
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#
# cligen 7.8.0, for clixon 7.8.0. Overrides cligen 7.7.0 of the packages
# feed:
#   ./scripts/feeds uninstall cligen && ./scripts/feeds install -p netconf cligen
#
include $(TOPDIR)/rules.mk

PKG_NAME:=cligen
PKG_VERSION:=7.8.0
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/clicon/$(PKG_NAME)/tar.gz/$(PKG_VERSION)?
PKG_HASH:=ca4be82ccbb06159bcff80b2e3222ee57271f40e6ed51a0c00f92f1fbf6daad0

PKG_MAINTAINER:=Albrecht Lohofener <albrechtloh@gmx.de>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE.md

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/cligen
  SECTION:=libs
  CATEGORY:=Libraries
  URL:=https://www.cligen.se
  TITLE:=CLIgen command-line interface generator
endef

define Package/cligen/description
  CLIgen builds interactive command-line interfaces from grammar files
  at run time. It is a library of clixon.
endef

CONFIGURE_ARGS+= \
	--exec-prefix=/usr

CONFIGURE_ARGS:=$(filter-out --disable-dependency-tracking,$(CONFIGURE_ARGS))

# configure installs with "install -s" (the host strip) unless INSTALLFLAGS
# is set. Stripping is left to the package build.
CONFIGURE_VARS+= \
	INSTALLFLAGS=""

# scripts/version.sh takes the version, which becomes the soname, from
# "git describe" unless .version exists. The tarball has no .git.
define Build/Prepare
	$(call Build/Prepare/Default)
	echo "$(PKG_VERSION)" > $(PKG_BUILD_DIR)/.version
endef

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include
	$(CP) $(PKG_INSTALL_DIR)/usr/include/cligen $(1)/usr/include/
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libcligen.so* $(1)/usr/lib/
endef

define Package/cligen/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libcligen.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,cligen))
