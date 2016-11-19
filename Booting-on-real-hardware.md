This is a tutorial on booting Lemon on real hardware.

To do so without messing with your computer's hard drive, plug in a USB and do the following:

- Open up a Windows PC (this is possible on Linux but some of the steps may be different) and [Download Syslinux](https://www.kernel.org/pub/linux/utils/boot/syslinux/) (make sure you get the zip file and not something else) and extract syslinux.exe (found in \bios\win32) and mboot.c32 (found in \bios\com32\mboot) to your working directory. Then go and grab the [Lemon Kernel](https://github.com/fido2020/Lemon-OS/blob/master/Kernel/bin/kernel.sys) which you can get by going to our repo or building Lemon and navigating to Kernel\bin and grabbing `kernel.sys`.

- After you have retrieved the files open a command prompt at your working directory and type in the following  `syslinux.exe --install --mbr --active <drive>` now copy the kernel and mboot.c32 to your USB, create a file called mount.cfg, open the file and type in the following:
```
default Lemon

label Lemon
    kernel mboot.c32
    append kernel.sys
```

Now plug the USB into a PC, boot from the USB and enjoy!