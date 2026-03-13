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
- **macOS** (partial support)
- **Windows** (partial support)

## Getting Started

- Install and build: `AlpacaCore/docs/getting-started/installation.md`
- Build troubleshooting: `AlpacaCore/docs/building/troubleshooting.md`
- Driver list: `AlpacaCore/SUPPORTED-DRIVERS.md`

## Developer Resources

- AlpacaCore architecture: `AlpacaCore/docs/development/architecture.md`
- Driver development guide: `AlpacaCore/docs/development/driver-development.md`
- Testing guide: `AlpacaCore/docs/development/testing.md`

## AlpacaHTTP Docs

- AlpacaHTTP overview: `AlpacaHTTP/README.md`
