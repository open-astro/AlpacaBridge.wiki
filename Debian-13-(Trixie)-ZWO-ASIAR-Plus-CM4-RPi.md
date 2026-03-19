## Installing Debian 13 (Trixie) on a ZWO ASIAR Plus RPi
This guide covers installing the OS and the required dependencies and updating the kernel on a ZWO ASIAIR Plus CM4. This is the first gen ZWO ASIAIR Plus before ZWO moved to Rockchip. 

## # **NOTE: THESE INSTRUCTIONS WILL NOT WORK ON THE ZWO ROCKCHIP DEVICES**

## Flashing the SD Card

Download the Raspberry Pi Imager for your OS from the official site:
[https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

Available for Windows, macOS, and Linux.

### Steps

First watch the following video to backup your ASAIR Plus incase you want to use ASAIR in the futurue
[Backup ASIAIR Plus](https://www.youtube.com/watch?v=gkMBu-fbLjI&list=PLwYr7yqY13MNph2mmXNKIPmb50osX7Fmo&index=2)

1. Insert the USB Cable from the ASIAIR
2. Open Raspberry Pi Imager
3. Click **Choose Device** and select your Raspberry Pi model
4. Click **Choose OS** and select **Raspberry Pi OS (64-bit)** — choose either the Desktop or Lite (headless) version
5. Click **Choose Storage** and select your SD card
6. Click **Next** — you will be prompted to apply OS customisation settings
7. It is recommended to configure the following before flashing:
   - Hostname
   - Username and password
   - Wi-Fi credentials (if not using ethernet)
   - Enable SSH under the **Services** tab for remote access
8. Click **Save**, then **Yes** to apply settings
9. Click **Write** and wait for the process to complete
10. Once verified, remove the SD card and insert it into your Raspberry Pi

### Remote Access

Two remote access options are available:

- **SSH** — Enabled during the flashing process via the Imager settings. Recommended for headless setups and works on a local network without internet access. Connect using an SSH client such as Terminal (macOS/Linux) or [PuTTY](https://www.putty.org/) on Windows
- **Raspberry Pi Connect** — A newer option from Raspberry Pi that allows remote access via a browser without needing to be on the same local network. Requires an active internet connection on both the Pi and the connecting device. See [https://connect.raspberrypi.com](https://connect.raspberrypi.com) for setup instructions

### Make sure the system is up to date
- NOTE #1: If you are using RPi Connect it may disconnect you during the middle of the update, just simply reconnect.
- NOTE #2: If asked to for the master refences choose Y

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

## Kernel Update

**Note: kernel 6.12.75 is required to ensure ZWO EAF/EFW hardware compatibility. Without it, devices besides ZWO may or may not be recognized. Please check the kernel version.**

```bash
uname -r
```
You should be on 6.12.75 or higher. If not please run the ```sudo rpi-update```

```bash
sudo rpi-update
```
Once the update is complete run one more reboot

```bash
sudo reboot now
```

### After Reboot
Once the reboot is completed check your kernel version

## USB Fix
By default the ZWO ASIAIR used to need a kernel fix specially if you are running and older version of Debian like Bookworm. However with Trixie the kernel works fine as long as you are on version 6.12.75 or higher. However we just need to install the ZWO Fimrward driver for their custom `xhci-pci-renesas` board. These steps will walk you though it.

1. Reconnect with the SSH or Raspberry Pi Connect
2. Download the Renesas Firmware using the following commands

Download the firmware directly to the kernel firmware search path:

```bash
sudo wget -O /lib/firmware/renesas_usb_fw.mem \
  https://raw.githubusercontent.com/open-astro/uPD72020x/master/UPDATE.mem
```

Update the initramfs so the firmware is available at boot, then reboot:

```bash
sudo update-initramfs -u
sudo reboot
```

After rebooting, confirm the firmware loaded successfully:

```bash
dmesg | grep -i renesas
```

You should see a line similar to:

```
xhci_pci 0000:xx:xx.x: Firmware for Renesas uPD720201 v3.0.3.0 has been uploaded.
```