# Install a package

```
$ arm_now start armv5-eabi
# opkg list | grep gdb
# opkg install gdb # already installed
# opkg install gdb_legacy # for mips32el
# opkg install python
# opkg install strace # already installed
# opkg install binutils
# opkg install gcc # might need more disk space, check the arm_now resize command
```