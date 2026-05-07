# Installing Debian 13 (Trixie) on a NUC (AMD & Intel)

Download the Debian 13 ISO from the official site:
[https://www.debian.org/distrib/](https://www.debian.org/distrib/)

For a NUC, download the **64-bit PC netinst or live ISO**.

### What You Will Need

- A USB drive (4GB or larger)
- A tool to flash the ISO such as [Balena Etcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/) (Windows only)

### Flashing the ISO to USB

1. Download and open your preferred flashing tool
2. Select the Debian 13 ISO
3. Select your USB drive
4. Click **Flash** and wait for the process to complete

### Installing Debian 13

1. Insert the USB drive into your NUC
2. Power on the NUC and press **F10** to open the boot menu (may vary by NUC model)
3. Select your USB drive from the boot menu
4. Select **Graphical Install** from the Debian boot menu
5. Follow the on screen prompts:
   - Select your language, location, and keyboard layout, and network
   - Set your hostname
   - ****DO NOT set a root password**** - If you set a root password your user account will need to be added later
   - Setup your user account
   - Configure the clock
   - Partition your disk — if unsure, select **Guided - use entire disk** and choose your disk
   - Partion disk to use **All files in one partition** and choose **Finish partitioning and write changes to disk**
   - Choose yes to write changes to disk
   - Package manger choose your region
   - Software selection - If you want headless uncheck Debian desktop enviornment and GNOME 
   - Software selection - Also checkmark SSH Server so you can SSH to device
6. Once installation is complete the NUC will reboot
7. Remove the USB drive when prompted and allow the system to boot into Debian 13

### Remote Access

  Connect using Terminal (macOS/Linux) or [PuTTY](https://www.putty.org/) on Windows

### Make sure the system is up to date

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

# Install AlpacaBridge

The following link will take you to the APT repository to install AlpacaBridge

[https://apt.openastro.net/](https://apt.openastro.net/)

### Windows PC Install
Once your NUC is setup install the following apps to image the night sky on a Laptop or Desktop

1. [AlpacaBridge Setup](https://www.youtube.com/watch?v=nVAS45OTltA&t=698s)
2. [NINA](https://nighttime-imaging.eu/)
3. [ASTAP](https://www.hnsky.org/astap.htm)
4. [PHD2 Alpaca](https://github.com/open-astro/phd2-alpaca/releases/tag/1.2.0)
