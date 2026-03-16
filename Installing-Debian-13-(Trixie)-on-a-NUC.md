## Installing Debian 13 (Trixie) on a NUC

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
   - Select your language, location, and keyboard layout
   - Set your hostname
   - ****DO NOT set a root password**** - If you set a root password your user account will need to be added later
   - Setup your user account
   - Partition your disk — if unsure, select **Guided - use entire disk**
   - Select your software — a minimal install is recommended for a headless setup
6. Once installation is complete the NUC will reboot
7. Remove the USB drive when prompted and allow the system to boot into Debian 13

### Remote Access

- **SSH** — Install and enable SSH after first boot:
```bash
  sudo apt install openssh-server
  sudo systemctl enable ssh --now
```
  Connect using Terminal (macOS/Linux) or [PuTTY](https://www.putty.org/) on Windows