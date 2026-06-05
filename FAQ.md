# RetroPi5 ISO Frequently Asked Questions

---

# General Questions

## What is RetroPi5 ISO?

RetroPi5 ISO is a custom gaming-focused operating system image for Raspberry Pi 5 systems.

It combines:

- Raspberry Pi OS Trixie
- RetroPie
- EmulationStation
- RetroArch

into a ready-to-use package with an automated first-boot setup experience.

---

## Is RetroPi5 ISO affiliated with RetroPie?

No.

RetroPi5 ISO is an independent community project built using RetroPie and other open-source software.

RetroPie remains a separate project with its own maintainers and licensing.

---

## Why is it called an ISO if it uses an IMG file?

Historically many users refer to operating system images as "ISOs."

Technically, Raspberry Pi systems use:

```text
.img
.img.xz
```

disk images rather than traditional ISO images.

The project name remains RetroPi5 ISO for branding purposes.

---

# Installation Questions

## What hardware is supported?

Officially supported:

- Raspberry Pi 5 4GB
- Raspberry Pi 5 8GB
- Raspberry Pi 5 16GB

---

## What size microSD card should I use?

Minimum:

- 32GB

Recommended:

- 64GB or larger

For best performance:

- UHS-I
- A2-rated cards

---

## Can I use a USB SSD?

Yes.

Many users prefer USB SSDs because they provide:

- Faster load times
- Better reliability
- Longer lifespan

---

## Which flashing software should I use?

Recommended:

- Raspberry Pi Imager

Also compatible with:

- Balena Etcher
- Raspberry Pi Imager
- Win32 Disk Imager

---

# First Boot Questions

## What happens during first boot?

The setup wizard will guide you through:

- Hostname selection
- Username creation
- Password creation
- Wi-Fi setup
- Locale configuration
- Timezone configuration

Once complete:

- SSH keys are generated
- Machine identity is created
- System configuration is finalized

---

## Can I skip Wi-Fi setup?

Yes.

Wi-Fi configuration is optional.

Networking can be configured later.

---

## Can I change my hostname later?

Yes.

Edit:

```text
/etc/hostname
```

and:

```text
/etc/hosts
```

or use hostname management tools.

---

# ROM Questions

## Are ROMs included?

No.

RetroPi5 ISO does not include:

- ROMs
- Commercial games
- Copyrighted game assets

Users must obtain their own legally.

---

## Where do ROMs go?

ROM directories are located in:

```text
~/RetroPie/roms/
```

Examples:

```text
~/RetroPie/roms/nes
~/RetroPie/roms/snes
~/RetroPie/roms/genesis
```

---

## Can I transfer ROMs over the network?

Yes.

Methods include:

- Samba shares
- SFTP
- SCP
- USB transfer

---

# BIOS Questions

## Are BIOS files included?

No.

BIOS files are not distributed with RetroPi5 ISO.

---

## Where do BIOS files go?

Place BIOS files in:

```text
~/RetroPie/BIOS/
```

---

# Controller Questions

## What controllers are supported?

Most USB and Bluetooth controllers supported by Linux and RetroPie should work.

Examples:

- Xbox controllers
- PlayStation controllers
- 8BitDo controllers
- Generic USB gamepads

---

## Why is my controller not detected?

Check:

- USB cable
- Bluetooth pairing
- Power level
- Controller compatibility

Restart EmulationStation after connecting.

---

# Networking Questions

## Does RetroPi5 ISO support Wi-Fi?

Yes.

Networking is managed using NetworkManager.

---

## Does it support Ethernet?

Yes.

Ethernet is supported out of the box.

---

## Can I use SSH?

Yes.

SSH can be enabled after installation.

---

# Updating Questions

## How do I update the operating system?

Run:

```bash
sudo apt update
sudo apt full-upgrade
```

---

## How do I update RetroPie?

Run:

```bash
sudo ~/RetroPie-Setup/retropie_setup.sh
```

and select the update options.

---

# Troubleshooting

## System does not boot

Check:

- SD card integrity
- Power supply
- Flashing process
- HDMI cable

Try reflashing the image.

---

## No audio

Verify:

- Correct audio output
- Volume levels
- HDMI connection

---

## Wi-Fi will not connect

Verify:

- SSID spelling
- Password accuracy
- Signal strength

---

# Project Questions

## Is RetroPi5 ISO free?

Yes.

RetroPi5 ISO is provided free of charge.

---

## Can I redistribute it?

Yes, subject to the project's license and the licenses of included software.

Do not redistribute:

- Commercial ROMs
- Proprietary BIOS files
- Copyrighted game content

---

## Where can I report bugs?

Use the GitHub Issues page for the project.

Include:

- Version
- Hardware
- Steps to reproduce
- Relevant logs

---

## How can I contribute?

See:

CONTRIBUTING.md

for contribution guidelines and project standards.