# Installing Debian 13 (Trixie) on a ASIAIR Plus Rockchip

<img width="400" alt="asiairplus" src="https://github.com/user-attachments/assets/6f537192-c8e5-4fe1-abbf-a41513c8e2d3" />


## Prerequisites
In this video I walk through OpenAstro Linux: a project that swaps the stock ZWO firmware on the ASIAIR Plus (RK3568) with Debian 13 Trixie, while keeping all the hardware working — USB, WiFi, DC ports, LEDs, and GPIO. You can roll back to stock at any time from your backup.
What's covered:

* Building rk-flashtool (a maintained fork of rkdeveloptool)
* Jailbreaking the ASIAIR over the network to enable SSH
* Backing up the stock eMMC (~7.7 GB)
* Flashing OpenAstro Linux
* First boot and SSH access
* How to restore stock firmware if you change your mind

[![Video Title](https://img.youtube.com/vi/xtFwemIHrkA/0.jpg)](https://www.youtube.com/watch?v=xtFwemIHrkA)

# Fixing the Clock on ASIAIR Plus (Debian/Trixie)

After replacing the OS, the system clock may be incorrect, causing `apt update` to fail with signature verification errors like "Not live until ...". Fix this by setting the correct time and installing an NTP client.

## Step 1: Set the Clock Manually

```bash
sudo date -s "2026-05-07 12:00:00"
```

Replace the date/time with the actual current date and time.

## Step 2: Verify apt Works

```bash
sudo apt update
```

This should now succeed without signature errors.

## Step 3: Install an NTP Client

Try `systemd-timesyncd` first:

```bash
sudo apt install systemd-timesyncd -y
sudo timedatectl set-ntp true
```

If that's not available, install `chrony` instead:

```bash
sudo apt install chrony -y
sudo systemctl enable --now chrony
```

## Step 4: Verify

```bash
timedatectl status
```

You should see **System clock synchronized: yes** after a moment, confirming the clock will stay accurate across reboots.

# Install AlpacaBridge

The following link will take you to the APT repository to install AlpacaBridge

[https://apt.openastro.net/](https://apt.openastro.net/)

### Windows PC Install
Once your ASIAIR is setup install the following apps to image the night sky on a Laptop or Desktop

1. [AlpacaBridge Setup](https://www.youtube.com/watch?v=nVAS45OTltA&t=698s)
2. [NINA](https://nighttime-imaging.eu/)
3. [ASTAP](https://www.hnsky.org/astap.htm)
4. [PHD2 Alpaca](https://github.com/open-astro/phd2-alpaca/releases/tag/1.2.0)


