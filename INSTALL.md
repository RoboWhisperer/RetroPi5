# INSTALL.md

# RetroPi5 ISO Installation Guide

---

## Requirements

### Hardware

* Raspberry Pi 5
* microSD card (32GB minimum)
* Power supply
* HDMI display
* USB keyboard (recommended for first boot)

### Software

* Raspberry Pi Imager
* RetroPi5 ISO image

---

## Downloading the Image

Download the latest release from the GitHub Releases page.

Files included:

RetroPi5_vX.X.X.img.xz

SHA256SUMS

Release Notes

---

## Verify the Download

Windows PowerShell:

`Get-FileHash RetroPi5_vX.X.X.img.xz -Algorithm SHA256`

Compare output to SHA256SUMS.

---

## Flashing the Image

### Raspberry Pi Imager

1. Open Raspberry Pi Imager.
2. Select Raspberry Pi 5.
3. Choose Custom Image.
4. Select RetroPi5_vX.X.X.img.xz.
5. Select target SD card.
6. Click Write.

**DO NOT APPLY CUSTOMIZATION WITH IMAGER**
Wait for completion.

---

## First Boot

Insert SD card.

Power on Raspberry Pi.

The RetroPi5 Setup Wizard will launch automatically.

---

## Setup Wizard

The wizard will request:

### Hostname

Example:

retropi5

### Username

Example:

player1

### Password

Create a secure password.

### Wi-Fi

Enter:

* SSID
* Password

### Timezone

Example:

America/New_York

### Locale

Example:

en_US.UTF-8

---

## Completion

After configuration:

* System reboots
* SSH keys regenerate
* Machine ID regenerates
* Networking initializes

---

## Enabling Auto-boot

After rebooting:

1. Login to Pi
2. Run `sudo ~/RetroPie-Setup/retropie_setup.sh`
3. Navigate to `Configuration / Tools`
4. Select `Autoboot`
5. Exit setup wizard
6. Reboot

---

## Adding ROMs

ROM directory:

~/RetroPie/roms/

Example:

~/RetroPie/roms/nes
~/RetroPie/roms/snes
~/RetroPie/roms/genesis

---

## Adding BIOS Files

BIOS directory:

~/RetroPie/BIOS/

Consult emulator documentation for required BIOS files.

---

## Updating

Terminal:

```
sudo apt update
sudo apt full-upgrade
```

Follow release notes before major upgrades.

---

## Troubleshooting

### No Audio

Verify:

* HDMI connected
* Audio output selected
* Volume not muted

### No Wi-Fi

Verify:

* Correct SSID
* Correct password
* NetworkManager service running

### Controller Not Detected

Reconnect controller.

Restart EmulationStation.

Check USB cable.

---

## Reinstallation

Flash image again using Raspberry Pi Imager.

Re-run setup wizard.

---

## Additional Documentation

See:

docs/

for advanced configuration.
