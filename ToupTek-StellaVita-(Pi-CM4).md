# Installing Debian 13 (Trixie) on a ToupTek StellaVita

<img width="400" alt="touptek" src="https://github.com/user-attachments/assets/ae088708-74b6-4fa5-9591-aebb50fa006a" />


## Prerequisites

All commands in this guide must be run from a Linux machine. **Ubuntu 22.04 LTS or newer is recommended** — it's widely supported, beginner-friendly, and works well with the tools used here. Any modern Ubuntu or Debian-based distro will work.

If you don't have a Linux machine available, you can run Ubuntu in a virtual machine using [VirtualBox](https://www.virtualbox.org/) (free) on Windows or macOS.

---

## Flashing the StellaVita

Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) for your operating system.

Before proceeding, watch the video below to back up your StellaVita in case you want to restore it to its original software later. The video covers the ASIAIR Plus RPi, but the process is identical — the only difference is that the StellaVita does not require external power to boot, just a USB to USB-C cable and a paperclip to short the pins out like the image shows below.

[![Backup ToupTek StellaVita](https://img.youtube.com/vi/nVAS45OTltA/0.jpg)](https://www.youtube.com/watch?v=nVAS45OTltA&t=265s)

<img width="500" height="433" alt="image" src="https://github.com/user-attachments/assets/de035a79-7781-48b7-9d2b-e7f67dc5d166" />

### Steps

1. Install [RPIBOOT](https://github.com/raspberrypi/usbboot) on your Ubuntu machine
2. Connect the StellaVita to your Ubuntu machine via USB and run `sudo rpi-boot`
3. Open Raspberry Pi Imager
4. Click **Choose Device** and select your Raspberry Pi model
5. Click **Choose OS** and select **Raspberry Pi OS (64-bit)** — Desktop or Lite depending on your preference
6. Click **Choose Storage** and select your SD card
7. Click **Next** and apply OS customisation settings. Configure the following before flashing:
   - Hostname
   - Username and password
   - Wi-Fi credentials (if not using Ethernet)
   - SSH (under the **Services** tab)
8. Click **Save**, then **Yes**
9. Click **Write** and wait for the process to complete
10. Once verified, remove the SD card and insert it into your device

### Remote Access

Two options are available for remote access:

- **SSH** — Configured during flashing. Works on a local network without internet access. Connect using Terminal (macOS/Linux) or [PuTTY](https://www.putty.org/) (Windows).
- **Raspberry Pi Connect** — Browser-based remote access that works without being on the same local network. Requires an active internet connection on both devices. See [connect.raspberrypi.com](https://connect.raspberrypi.com) for setup.

### Keep the System Up to Date

> **Note 1:** RPi Connect may disconnect during the update — reconnect once it completes.
> **Note 2:** If prompted about master references, choose `Y`.

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```
---

## USB Fix

On Trixie with kernel 6.12.75 or higher, no kernel patch is needed. You only need to install the Renesas firmware for their custom `xhci-pci-renesas` USB controller.

1. Reconnect via SSH or Raspberry Pi Connect
2. Download the Renesas firmware to the kernel firmware search path:

```bash
sudo wget -O /lib/firmware/renesas_usb_fw.mem \
  https://raw.githubusercontent.com/open-astro/uPD72020x/master/UPDATE.mem
```

3. Rebuild the initramfs and reboot:

```bash
sudo update-initramfs -u
sudo reboot
```

---

## Boot Config Update

A few lines need to be added to `/boot/firmware/config.txt` to enable the 12V GPIO output for the StellaVita's power pins.

```bash
sudo nano /boot/firmware/config.txt
```

Scroll to the `[all]` section at the bottom and add the following lines beneath it:

```
# Enable 12V GPIO output
gpio=18,10,17,4,9,11=op,dh,pu
```
You can remove any power ports that you don’t want. 18=port1, 10=port2, 17=port3, and 4=port4 under the [all] line at the bottom of the config.txt.

**NOTE: GPIO 9 and 11 are used to power the Cypress USB hub**

Save and exit with `Ctrl+X`, `Y`, `Enter`, then reboot:

```bash
sudo reboot now
```

After rebooting, confirm the firmware loaded successfully:

```bash
dmesg | grep -i renesas
```

You should see output similar to:

```
[    6.312693] xhci-pci-renesas 0000:01:00.0: xHCI Host Controller
[    6.312728] xhci-pci-renesas 0000:01:00.0: new USB bus registered, assigned bus number 2
[    6.320647] xhci-pci-renesas 0000:01:00.0: hcc params 0x014051cf hci version 0x100 quirks 0x0000000100000010
[    6.322072] xhci-pci-renesas 0000:01:00.0: xHCI Host Controller
[    6.322102] xhci-pci-renesas 0000:01:00.0: new USB bus registered, assigned bus number 3
[    6.322118] xhci-pci-renesas 0000:01:00.0: Host supports USB 3.0 SuperSpeed
[    6.591883] usb 2-1: new high-speed USB device number 2 using xhci-pci-renesas
[   48.371803] usb 2-3: new high-speed USB device number 3 using xhci-pci-renesas
[   50.424513] usb 3-3: new SuperSpeed USB device number 2 using xhci-pci-renesas
```

# Install AlpacaBridge

The following link will take you to the APT repository to install AlpacaBridge

[https://apt.openastro.net/](https://apt.openastro.net/)

### Windows PC Install
Once your StellaVita is setup install the following apps to image the night sky  on a Laptop or Desktop

1. [AlpacaBridge Setup](https://www.youtube.com/watch?v=nVAS45OTltA&t=698s)
2. [NINA](https://nighttime-imaging.eu/)
3. [ASTAP](https://www.hnsky.org/astap.htm)
4. [PHD2 Alpaca](https://github.com/open-astro/phd2-alpaca/releases/tag/1.2.0)

