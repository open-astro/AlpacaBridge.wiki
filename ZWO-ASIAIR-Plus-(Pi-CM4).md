# Installing Debian 13 (Trixie) on a ZWO ASIAIR Plus RPi

<img width="400" alt="asiairplus" src="https://github.com/user-attachments/assets/7d7db669-230d-4ac6-884d-deaa7a45ba5f" />


This guide covers installing the OS, required dependencies, on a ZWO ASIAIR Plus CM4. This is the first-gen ZWO ASIAIR Plus, before ZWO moved to Rockchip.

> ⚠️ **NOTE: THESE INSTRUCTIONS WILL NOT WORK ON ZWO ROCKCHIP DEVICES**

---

## Prerequisites

All commands in this guide must be run from a Linux machine. **Ubuntu 22.04 LTS or newer is recommended** — it's widely supported, beginner-friendly, and works well with the tools used here. Any modern Ubuntu or Debian-based distro will work.

If you don't have a Linux machine available, you can run Ubuntu in a virtual machine using [VirtualBox](https://www.virtualbox.org/) (free) on Windows or macOS.

---

### Flashing the ASIAIR Plus

Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/) for your operating system.

Before proceeding, watch the following video to back up your ASIAIR Plus in case you want to use it with ZWO software in the future:
[Backup ASIAIR Plus](https://www.youtube.com/watch?v=gkMBu-fbLjI&list=PLwYr7yqY13MNph2mmXNKIPmb50osX7Fmo&index=2)

### Steps

1. Install [RPIBOOT](https://github.com/raspberrypi/usbboot) on your Ubuntu machine
2. Connect the ASIAR Plus to your Ubuntu machine via USB and run `sudo rpi-boot`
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

4. After rebooting, confirm the firmware loaded successfully:

```bash
dmesg | grep -i renesas
```

You should see output similar to:

```
[   11.737016] xhci-pci-renesas 0000:01:00.0: xHCI Host Controller
[   11.737053] xhci-pci-renesas 0000:01:00.0: new USB bus registered, assigned bus number 2
[   11.745989] xhci-pci-renesas 0000:01:00.0: hcc params 0x014051cf hci version 0x100 quirks 0x0000000100000010
[   11.746483] xhci-pci-renesas 0000:01:00.0: xHCI Host Controller
[   11.746500] xhci-pci-renesas 0000:01:00.0: new USB bus registered, assigned bus number 3
[   11.746514] xhci-pci-renesas 0000:01:00.0: Host supports USB 3.0 SuperSpeed
[   11.997391] usb 2-1: new high-speed USB device number 2 using xhci-pci-renesas
[ 1219.561568] usb 2-4: new full-speed USB device number 3 using xhci-pci-renesas
```

---

## Boot Config Update

We need to add a few lines to `/boot/firmware/config.txt` to enable the 12V GPIO output for the ASIAIR's power pins.

Open the file in a text editor:
```bash
sudo nano /boot/firmware/config.txt
```

Scroll to the bottom of the file and locate the `[all]` section. Add the following lines underneath it:
```
# Enable 12V GPIO output
gpio=12,13,26,18=op,dh,pu
```

If the `[all]` section does not exist, add it along with the lines:
```
[all]
# Enable 12V GPIO output
gpio=12,13,26,18=op,dh,pu
```

Save and exit by pressing `Ctrl+X`, then `Y`, then `Enter`.

Then reboot for the changes to take effect:
```bash
sudo reboot now
```

# Install AlpacaBridge

The following link will take you to the APT repository to install AlpacaBridge

[https://apt.openastro.net/](https://apt.openastro.net/)

### Windows PC Install
Once your ASIAIR is setup install the following apps to image the night sky on a Laptop or Desktop

1. [AlpacaBridge Setup](https://www.youtube.com/watch?v=nVAS45OTltA&t=698s)
2. [NINA](https://nighttime-imaging.eu/)
3. [ASTAP](https://www.hnsky.org/astap.htm)
4. [PHD2 Alpaca](https://github.com/open-astro/phd2-alpaca/releases/tag/1.2.0)
