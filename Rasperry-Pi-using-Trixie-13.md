## Overview
This guide covers installing the required dependencies and updating the kernel on a Raspberry Pi running Debian Trixie. A Raspberry Pi 4 or 5 is recommended — an RPi 3B+ will work but is not recommended due to its lack of USB 3.0, which will significantly impact camera performance and overall system responsiveness.


### Dependencies used for AlpacaBridge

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

```bash
sudo apt update && sudo apt full-upgrade && sudo reboot
```

### Note: rpi-update is required to ensure ZWO EAF/EFW hardware compatibility. Without it, devices besides ZWO may or may not be recognized.

```bash
sudo rpi-update
```
Once the update is complete run one more reboot

```bash
sudo reboot now
```

### After Reboot
Once the reboot is completed check your kernel version

```bash
uname -r
```
You should be on at least 6.12.75-v8-16+. If not please run the ```sudo rpi-update``` again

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

