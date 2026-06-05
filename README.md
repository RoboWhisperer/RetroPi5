# README.md

# RetroPi5 ISO

A Raspberry Pi 5 Retro Gaming Distribution

Built on Raspberry Pi OS Trixie and RetroPie

Created by RoboWhisperer

---

## Overview

RetroPi5 ISO is a custom Raspberry Pi 5 operating system image designed to provide a streamlined retro gaming experience using RetroPie and EmulationStation.

The project focuses on:

* Easy installation
* First-boot setup
* Raspberry Pi 5 optimization
* Clean distribution practices
* Open-source development

RetroPi5 ISO is intended for users who want a preconfigured RetroPie environment without manually installing and configuring every component.

---

## Features

### Operating System

* Raspberry Pi OS Trixie (64-bit)

### Frontend

* EmulationStation

### Emulator Framework

* RetroArch

### RetroPie Components

Installed using RetroPie-Setup.

### First-Boot Wizard

On first startup users can configure:

* Hostname
* Username
* Password
* Wi-Fi
* SSH
* Timezone
* Locale

### Security Features

Each installation generates:

* New SSH host keys
* New machine identity
* Unique network configuration

No personal credentials from the build system are included.

---

## Hardware Requirements

### Supported Hardware

* Raspberry Pi 5 (4GB)
* Raspberry Pi 5 (8GB)
* Raspberry Pi 5 (16GB)

### Storage Requirements

Minimum:

* 32GB microSD card

Recommended:

* 64GB+
* A2-rated microSD card

### Power Requirements

Recommended:

* Official Raspberry Pi 5 power supply

---

## Installation

1. Download latest release.
2. Verify checksum.
3. Flash image using Raspberry Pi Imager. **Do not apply customization with Imager.**
4. Insert SD card.
5. Power on Raspberry Pi.
6. Complete setup wizard.
7. Add ROMs and BIOS files.

Detailed instructions are available in INSTALL.md.

---

## ROM Policy

No ROMs are included.

Users are responsible for ensuring compliance with local laws and licensing requirements.

---

## BIOS Policy

No BIOS files are included.

Some emulators require BIOS files to be placed in:

~/RetroPie/BIOS

---

## Support

Please review documentation before opening an issue.

Documentation:

docs/

---

## Contributing

Contributions are welcome.

Please read CONTRIBUTING.md.

---

## Security

Please read SECURITY.md.

---

## License

See LICENSE.

---

## Credits

RetroPie Project

Raspberry Pi Foundation

RetroArch Developers

EmulationStation Developers

RoboWhisperer
