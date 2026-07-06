Welcome to AlpacaBridge. This project provides a unified bridge between Alpaca device drivers and
networked Alpaca clients, making it easy to expose cameras, mounts, focusers, and other devices
over HTTP.

## What AlpacaBridge Includes

- **AlpacaCore**: The vendor-neutral C++ core that implements Alpaca device models and behavior.
- **AlpacaHTTP**: The HTTP/JSON transport layer that exposes AlpacaCore devices over the network.
- **Service tooling**: Scripts and configs to build, run, and manage the server as a system service.

## Platform Support

AlpacaBridge is designed to run on:

- **Debian 13 Trixie** (primary target)
- **Supported Hardware** iOptron iMate, Raspberry Pi (3, 4, & 5), ToupTek StellaVita, ZWO ASIAIR Plus (Pi CM4), ZWO ASIAIR Plus (RK3568), ZWO ASIAIR Pro
