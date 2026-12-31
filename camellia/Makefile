# SPDX-License-Identifier: GPL-2.0
#
# The out-of-tree half of build.sh, as one external module directory for
# Android build systems (TARGET_KERNEL_EXT_MODULES). The caller passes
# KERNEL_SRC, O and the toolchain; the kernel and its modules are built.

DM := kernel_device_modules-6.6
GPU := vendor/mediatek/kernel_modules/gpu
CONN := vendor/mediatek/kernel_modules/connectivity
RELEASE = $(shell cat $(O)/include/config/kernel.release)
DEST = $(INSTALL_MOD_PATH)/lib/modules/$(RELEASE)/camellia
STRIP ?= llvm-strip

kmake = +$(MAKE) -C $(KERNEL_SRC) KCONFIG_EXT_PREFIX=$(DM)/ TOP=$(KERNEL_SRC) \
	DEVICE_MODULES_REL_DIR=$(DM) DEVICE_MODULES_PATH=$(KERNEL_SRC)/$(DM) \
	DEVCIE_MODULES_INCLUDE=-I$(KERNEL_SRC)/$(DM)/include
symvers = KBUILD_EXTRA_SYMBOLS="$(addsuffix /Module.symvers,$(addprefix $(O)/,$(1)))"

# The connectivity drivers look for their dependencies next to the kernel
# output directory, not inside it.
modules:
	mkdir -p $(O)/$(DM) $(O)/vendor
	ln -sfn $(notdir $(O))/$(DM) $(O)/../$(DM)
	ln -sfn $(notdir $(O))/vendor $(O)/../vendor
	$(kmake) M=$(DM) modules
	$(kmake) M=$(GPU) BUILD_RULE=OOT CONFIG_MALI_MEMORY_GROUP_MANAGER=y \
		CONFIG_MALI_PROTECTED_MEMORY_ALLOCATOR=y CONFIG_DMA_SHARED_BUFFER_TEST_EXPORTER=y \
		$(call symvers,$(DM)) modules
	$(kmake) M=$(CONN)/common $(call symvers,$(DM)) modules
	$(kmake) M=$(CONN)/wlan/adaptor/build/connac1x $(call symvers,$(DM) $(CONN)/common) modules
	$(kmake) M=$(CONN)/wlan/core/gen4m MODULE_NAME=wlan_drv_gen4m_6833 SEGMENT=SP \
		$(call symvers,$(DM) $(CONN)/common $(CONN)/wlan/adaptor/build/connac1x) modules
	$(kmake) M=$(CONN)/bt/mt66xx/wmt BT_PLATFORM=connac1x LOG_TAG="[BT_Drv][wmt]" \
		$(call symvers,$(DM) $(CONN)/common) modules
	$(kmake) M=$(CONN)/gps/gps_stp MODULE_NAME=gps_drv $(call symvers,$(DM) $(CONN)/common) modules
	$(kmake) M=$(CONN)/fmradio/Build/mt6631_6635 KCFLAGS=-DMT6631_FM \
		$(call symvers,$(DM) $(CONN)/common) modules

# Only what the phone loads: the MediaTek tree builds hundreds of drivers for
# other chips.
modules_install:
	rm -rf $(DEST)
	mkdir -p $(DEST)
	for ko in $$(cat ramdisk-modules.txt); do \
		src=$$(find $(O)/$(DM) $(O)/vendor -name "$$ko" -print -quit); \
		[ -z "$$src" ] || $(STRIP) --strip-debug -o $(DEST)/$$ko $$src || exit 1; \
	done

.PHONY: modules modules_install
