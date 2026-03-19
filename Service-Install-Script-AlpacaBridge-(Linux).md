This page documents how to install, update, and manage the AlpacaHTTP systemd service using `install_alpaca_service.sh`.

## Prereqs

- Linux system with systemd.
- Repo checked out at `/Users/joey/Documents/GitHub/AlpacaBridge` (or adjust paths accordingly).
- Build dependencies for AlpacaCore/AlpacaHTTP installed.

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

## Script Usage

```bash
./install_alpaca_service.sh <install|update|uninstall|status>
```

### Install

```bash
./install_alpaca_service.sh install
```

### Update (rebuild and restart)

```bash
./install_alpaca_service.sh update
```

### Uninstall

```bash
./install_alpaca_service.sh uninstall
```

### Status

```bash
./install_alpaca_service.sh status
```

## Environment Overrides

```bash
ALPACAHTTP_USE_BOOST_BEAST=ON|OFF
ALPACACORE_ENABLE_ALL_VENDORS=ON|OFF
ALPACA_INSTALL_UDEV_RULES=ON|OFF
ALPACA_GIT_PULL=ON|OFF          # update only
ALPACA_CLEAN_BUILD=ON|OFF       # install/update
```

Example:

```bash
ALPACA_CLEAN_BUILD=ON ALPACAHTTP_USE_BOOST_BEAST=ON ./install_alpaca_service.sh install
```

## Service Management (systemd)

The service is installed as `alpacahttp.service`.

### Start

```bash
sudo systemctl start alpacahttp.service
```

### Stop

```bash
sudo systemctl stop alpacahttp.service
```

### Restart

```bash
sudo systemctl restart alpacahttp.service
```

### Check if Running

```bash
sudo systemctl is-active alpacahttp.service
```

### Detailed Status

```bash
systemctl status alpacahttp.service --no-pager
```

### View Logs

```bash
sudo journalctl -u alpacahttp.service -n 50 --no-pager
```

## Verify It Rebooted After a Web UI Restart

1. Check `systemctl status` for a recent "Started AlpacaHTTP Server" timestamp:

```bash
systemctl status alpacahttp.service --no-pager
```

2. Confirm new startup logs:

```bash
sudo journalctl -u alpacahttp.service -n 50 --no-pager
```

## Optional: Enable on Boot

```bash
sudo systemctl enable alpacahttp.service
```

## Optional: Disable on Boot

```bash
sudo systemctl disable alpacahttp.service
```
