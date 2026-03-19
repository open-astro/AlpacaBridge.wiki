## Installing Debian 13 (Trixie) on a ZWO ASIAIR PRO RPi

This guide covers installing the OS, required dependencies, and updating the kernel on a ZWO ASIAIR Plus CM4. This is the first-gen ZWO ASIAIR Plus, before ZWO moved to Rockchip.

> ⚠️ **NOTE: THESE INSTRUCTIONS WILL NOT WORK ON ZWO ROCKCHIP DEVICES**

---

## Flashing the SD Card

Download the Raspberry Pi Imager for your OS from the [official site](https://www.raspberrypi.com/software/) (available for Windows, macOS, and Linux).

### Steps

Before proceeding, watch the following video to back up your ASIAIR Plus in case you want to use it with ZWO software in the future:
[Backup ASIAIR Plus](https://www.youtube.com/watch?v=gkMBu-fbLjI&list=PLwYr7yqY13MNph2mmXNKIPmb50osX7Fmo&index=2)

1. Insert the USB cable from the ASIAIR
2. Open Raspberry Pi Imager
3. Click **Choose Device** and select your Raspberry Pi model
4. Click **Choose OS** and select **Raspberry Pi OS (64-bit)** — choose either the Desktop or Lite (headless) version
5. Click **Choose Storage** and select your SD card
6. Click **Next** — you will be prompted to apply OS customisation settings
7. It is recommended to configure the following before flashing:
   - Hostname
   - Username and password
   - Wi-Fi credentials (if not using Ethernet)
   - Enable SSH under the **Services** tab for remote access
8. Click **Save**, then **Yes** to apply settings
9. Click **Write** and wait for the process to complete
10. Once verified, remove the SD card and insert it into your Raspberry Pi

### Remote Access

Two remote access options are available:

- **SSH** — Enabled during the flashing process via the Imager settings. Recommended for headless setups; works on a local network without internet access. Connect using an SSH client such as Terminal (macOS/Linux) or [PuTTY](https://www.putty.org/) (Windows).
- **Raspberry Pi Connect** — Allows remote access via a browser without needing to be on the same local network. Requires an active internet connection on both devices. See [connect.raspberrypi.com](https://connect.raspberrypi.com) for setup instructions.

### Keep the System Up to Date

> **Note 1:** If you are using RPi Connect, it may disconnect during the update — simply reconnect when it completes.
> **Note 2:** If prompted about master references, choose `Y`.
```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```
---

## Kernel Update

> **Note:** Kernel 6.12.75 or higher is required for ZWO EAF/EFW hardware compatibility. Without it, ZWO devices may not be recognized.

Check your current kernel version:
```bash
uname -r
```

As of this writing, a fresh Trixie install should already be on 6.12.75. If you are on 6.12.75 or higher you can skip to the next section. If for some reason you are on an older kernel, run:
```bash
sudo rpi-update
```

Then reboot:
```bash
sudo reboot now
```

After rebooting, verify the kernel version again before continuing.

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