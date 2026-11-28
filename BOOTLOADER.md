# Bootloader and Boot Architecture

## Intended architecture

```text
Stock boot chain / aboot
        |
        v
boot_b: lk2nd
        |
        v
system_b: ext2 Linux boot filesystem
        |
        v
extlinux.conf
        |
        v
Kernel + DTB + initramfs
        |
        v
pmOS_root: Debian root filesystem
        |
        v
switch_root / systemd
```

This is the design being investigated, not confirmation of a complete working deployment.

## Prior observations

- Fastboot and EDL communication were observed.
- The bootloader reported an unlocked state.
- Critical unlocking was not confirmed.
- Some fastboot boot attempts stalled.
- Multiple boot attempts produced a black screen.
- Successful transfer or writing of an image does not establish a successful boot.

## Policy

Retain the stock aboot and adapt the Ubuntu-derived boot architecture to SD-X501F hardware.

No flashing procedure is provided.