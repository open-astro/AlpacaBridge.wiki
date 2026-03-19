## Installing Debian 13 (Trixie) on a Rasperry Pi
This guide covers installing the OS and the required dependencies and updating the kernel on a Raspberry Pi running Debian Trixie. A Raspberry Pi 4 or 5 is recommended — an RPi 3B+ will work but is not recommended due to its lack of USB 3.0, which will significantly impact camera performance and overall system responsiveness.

## Flashing the SD Card

Download the Raspberry Pi Imager for your OS from the official site:
[https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

Available for Windows, macOS, and Linux.

### Steps

1. Insert your SD card into your computer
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

## Dependencies used for AlpacaBridge

```bash
sudo apt update && sudo apt install -y \
  build-essential \
  cmake \
  pkg-config \
  git \
  libusb-1.0-0-dev \
  libudev-dev \
  fxload \
  libboost-system-dev \
  nlohmann-json3-dev \
  catch2 \
  libcurl4-openssl-dev
```

### Make sure the system is up to date
- NOTE #1: If you are using RPi Connect it may disconnect you during the middle of the update, just simply reconnect.
- NOTE #2: If asked to for the master refences choose Y

```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

### Note: kernel 6.12.75-v8-16+ is required to ensure ZWO EAF/EFW hardware compatibility. Without it, devices besides ZWO may or may not be recognized. Please check the kernel version.

```bash
uname -r
```
You should be on 6.12.75-v8-16+ or higher. If not please run the ```sudo rpi-update```

```bash
sudo rpi-update
```
Once the update is complete run one more reboot

```bash
sudo reboot now
```

### After Reboot
Once the reboot is completed check your kernel version

## Troubleshooting
If you run into problems, check ```dmesg``` for power-related errors. The Raspberry Pi 5 requires 5V/5A — while it will run on the 5V/3A output from mounts like iOptron or ZWO, it will be underpowered and can not sustain all the USB Ports.

```
[ 6838.631023] usb usb1-port1: over-current change #29
[ 6838.631075] usb usb3-port1: over-current change #38
[ 6838.654641] usb usb2-port1: over-current change #43
[ 6838.654696] usb usb4-port1: over-current change #43
[ 6838.766589] usb usb3-port2: over-current change #36
[ 6838.766662] usb usb1-port2: over-current change #29
```

