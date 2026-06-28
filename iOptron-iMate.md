# Installing Debian 13 (Trixie) on a iOptron iMate Oprange Pi 3
<img width="400" alt="background-removed" src="https://github.com/user-attachments/assets/a85f1842-dbde-4b57-a508-8a92fe7a5ad7" />


## Prerequisites
Simply follow the instructions here [iMate Install](https://github.com/open-astro/openastro-imate) or click the video below.

[![Watch the video](https://img.youtube.com/vi/_N6AtgnM-LI/0.jpg)](https://www.youtube.com/watch?v=_N6AtgnM-LI&t=280s)

Once the iMate is loaded, SSH into the device before continuing. Use one of the following SSH clients depending on your operating system:

- **Windows:** [MobaXterm](https://mobaxterm.mobatek.net/) (or PuTTY, or Windows Terminal)
- **macOS:** Terminal (built-in)
- **Linux:** Terminal (built-in)

Connect using:
```bash
ssh @
```

Once connected, run the following command to update the operating system:
```bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
```

# Install AlpacaBridge

The following link will take you to the APT repository to install AlpacaBridge

[https://apt.openastro.net/](https://apt.openastro.net/)

### Windows PC Install
Once your ASIAIR is setup install the following apps to image the night sky on a Laptop or Desktop

1. [AlpacaBridge Setup](https://www.youtube.com/watch?v=nVAS45OTltA&t=1363s)
2. [NINA](https://nighttime-imaging.eu/)
3. [ASTAP](https://www.hnsky.org/astap.htm)
4. [PHD2 Alpaca](https://github.com/open-astro/phd2-alpaca/releases/)


