# marvel: derived from the stock module
KBUILD_OPTIONS += CONFIG_MOTO_LOCKING_2=y
KBUILD_OPTIONS += CONFIG_MOTO_MUTEX_INHERIT=y
KBUILD_OPTIONS += CONFIG_MOTO_RWSEM_INHERIT=y

include $(wildcard $(KERNEL_SRC)/$(DEVICE_MODULES_REL_DIR)/Makefile.include)

modules modules_install clean:
	$(MAKE) -C $(KERNEL_SRC) M=$(M) $(KBUILD_OPTIONS) KBUILD_EXTRA_SYMBOLS="$(EXTRA_SYMBOLS)" $(@)
