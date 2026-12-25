<img src="https://debugos.pages.dev/img/icon.svg" alt="DebugOS" width="64" height="64">

# DebugOS

An `x86_64` operating system built from scratch in Rust. Not Linux: custom kernel, desktop environment, filesystem, network stack, and web browser.

- Website: https://debugos.pages.dev
- Latest ISO: [debugos.iso](https://github.com/ErrorDanOfficial/debugOS/releases/latest/download/debugos.iso)

## Features

- Single live ISO booting on UEFI and BIOS via Limine
- Live Boot or direct disk installation from the running system
- Graphical desktop with windows, file manager, text editor, media players, and games
- Built-in web browser (HTML, CSS, JavaScript, WebSocket)
- Storage: FAT16, FAT32, and exFAT (read/write), NTFS (read-only), SATA, NVMe, and USB drives
- Networking (Ethernet, Wi-Fi, USB tethering), Bluetooth, and audio

## Run in QEMU

### Windows

1. Install QEMU from [qemu.org](https://www.qemu.org/download/#windows) or with `winget install SoftwareFreedomConservancy.QEMU`
2. Run in PowerShell or Command Prompt:

```bat
qemu-system-x86_64 -M q35 -m 512M -smp 4 -cdrom debugos.iso -boot d -nic user,model=e1000e -device qemu-xhci -device usb-kbd -device usb-mouse
```

VirtualBox and VMware can also boot `debugos.iso`.

### Linux

1. Install QEMU:
   - Ubuntu/Debian: `sudo apt install qemu-system-x86`
   - Arch: `sudo pacman -S qemu-full`
   - Fedora: `sudo dnf install qemu-system-x86`
2. Run:

```bash
qemu-system-x86_64 -M q35 -m 512M -smp 4 -cdrom debugos.iso -boot d \
  -nic user,model=e1000e -device qemu-xhci -device usb-kbd -device usb-mouse
```

Add `-enable-kvm` if KVM is available for hardware-accelerated execution.

### macOS

```bash
brew install qemu
qemu-system-x86_64 -M q35 -m 512M -smp 4 -cdrom debugos.iso -boot d \
  -nic user,model=e1000e -device qemu-xhci -device usb-kbd -device usb-mouse
```

## Run on Real Hardware (USB)

You can try DebugOS in Live Boot mode without modifying your drives, or install it to a disk with the built-in installer.

> **Warning:** Flashing an ISO with Rufus, balenaEtcher, or `dd` erases all data on the USB stick (Ventoy preserves existing files if already set up). Disable Secure Boot in your BIOS/UEFI settings before booting.

- **Ventoy (Windows / Linux):** Copy `debugos.iso` onto your Ventoy USB drive and select it from the Ventoy menu
- **Rufus (Windows):** Select `debugos.iso`, choose your USB stick, and click Start (ISO mode and DD mode both work)
- **balenaEtcher (Windows / Linux / macOS):** Select `debugos.iso`, choose your USB drive, and click Flash
- **`dd` (Linux / macOS):**
  - Linux: `sudo dd if=debugos.iso of=/dev/sdX bs=4M status=progress oflag=sync` (replace `/dev/sdX` with your USB device)
  - macOS: `diskutil unmountDisk /dev/diskN && sudo dd if=debugos.iso of=/dev/rdiskN bs=4m` (replace `N` with your USB disk number)

Boot from the USB stick using your PC's boot menu (typically `F12`, `F11`, `F8`, or `Esc` at startup).
