# INSTRUCTIONS.md

# RetroPi5 ISO User Instructions

---

## Daily Use

Power on device.

RetroPie will launch automatically.

Select system.

Select game.

Play.

---

## Accessing Configuration

RetroPie Menu:

Configuration / Tools

Available options:

* Wi-Fi
* Bluetooth
* Audio
* Controllers
* Updates

---

## Connecting to Network

### Wi-Fi

RetroPie Menu

→ Wi-Fi

or

Terminal:

`sudo nmcli`

---

## SSH Access

Enable:

`sudo systemctl enable ssh`

Connect:

`ssh username@hostname.local`

---

## Updating Emulator Packages

Run:

`sudo ~/RetroPie-Setup/retropie_setup.sh`

Choose:

Update RetroPie Setup Script

Then:

Update Installed Packages

---

## Backing Up Saves

Save directory:

~/RetroPie/saves

Recommended backup schedule:

Weekly

---

## Backing Up Entire System

Use:

USB Image Tool

or

Win32 Disk Imager

Create:

RetroPi5-backup.img

---

## Resetting Configuration

Restore from backup image.

or

Reflash latest release.

---

## Reporting Bugs

Open a GitHub Issue.

Include:

* Version
* Hardware
* Reproduction steps
* Logs

---

## Getting Help

Check:

* README.md
* INSTALL.md
* Documentation folder
* GitHub Issues

before opening a new issue.
