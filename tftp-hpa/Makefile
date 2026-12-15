#
# Copyright (C) 2006-2011 OpenWrt.org
#
# This is free software, licensed under the GNU General Public License v2.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=tftp-hpa
PKG_VERSION:=7.2
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=$(PKG_NAME)-$(PKG_VERSION)
PKG_SOURCE_URL:=https://git.kernel.org/pub/scm/network/tftp/tftp-hpa
PKG_MIRROR_HASH:=190d48f8dfc2a7067cffd05975196379fdf76f9e4c436ef57616399acf68489e

PKG_LICENSE:=BSD-3-Clause
PKG_LICENSE_FILES:=LICENSES/BSD-3-Clause.txt LICENSES/BSD-4-Clause-UC.txt

include $(INCLUDE_DIR)/package.mk

define Package/tftp-hpa/Default
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=File Transfer
  URL:=https://git.kernel.org/pub/scm/network/tftp/tftp-hpa.git/about/
endef

define Package/tftp-hpa
  $(call Package/tftp-hpa/Default)
  TITLE:=An enhanced version of the BSD TFTP client
  DEPENDS:=+libreadline
endef

define Package/tftpd-hpa
  $(call Package/tftp-hpa/Default)
  TITLE:=An enhanced version of the BSD TFTP server
  DEPENDS:=+libcap
endef

ifeq ($(CONFIG_GCC_USE_VERSION_14),y)
TARGET_CFLAGS += -std=gnu89
endif

CONFIGURE_ARGS += \
	CFLAGS="$(TARGET_CFLAGS) $(TARGET_CPPFLAGS)"

define Build/Compile
	$(MAKE) -C $(PKG_BUILD_DIR)
endef

define Package/tftp-hpa/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/tftp/tftp $(1)/opt/bin/tftp-hpa
endef

define Package/tftpd-hpa/install
	$(INSTALL_DIR) $(1)/opt/sbin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/tftpd/tftpd $(1)/opt/sbin/tftpd-hpa
endef

# XXX musl
define Package/tftp-hpa/extra_provides
	echo 'libc.so.6'
endef

Package/tftpd-hpa/extra_provides=$(Package/tftp-hpa/extra_provides)

$(eval $(call BuildPackage,tftp-hpa))
$(eval $(call BuildPackage,tftpd-hpa))
