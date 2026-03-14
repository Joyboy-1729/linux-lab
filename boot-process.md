# Linux Boot Process

Stages:

1. BIOS / UEFI
2. Bootloader
3. Kernel initialization
4. Init system (systemd)
5. User space

Commands to inspect boot:

dmesg
journalctl -b
systemd-analyze
