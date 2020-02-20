# Getting Started

## Hardware

## Raspberry Pi Overclocking

## Software
Raspberry Pi is a small computers that needs an operating system (OS) to operate just like you may probably have a copy of Windows OS installed in your computer. There are multiple operating systems that you can install into your raspberry board, however, the official operating system for the Raspberry Pi is **Raspbian**.

<img src="https://www.raspberrypi.org/app/uploads/2016/09/origdesk.jpg" width="55%"/>

Raspbian is a Debian Buster linux-based distribution specifically designed and optimized for the low-performance hardware of the Raspberry Pi.

### Third-Party Operating Systems
There are other operating systems for the Raspberry Pi available for download at https://www.raspberrypi.org/downloads/.

### I strongly recommend NOOBS or Raspbian
Specially if you are new to this, go with NOOBS.
- [NOOBS](https://www.raspberrypi.org/downloads/noobs/) is an easy operating system installer for beginners.
- [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is an image of the Raspbian operating system in which the OS is already pre-installed.

### Why NOOBS or Raspbian and NOT a Third-Party OS?

In general, it seems third-party operating systems are slowly starting to support the new Raspberry Pi 4 Model B but not quite yet. So, I would rather go with the official OS.

I tried Ubuntu 19.10 (non-LTS) but since I could not reach my router through LAN (or ethernet cable), I had many issues trying to setup the wireless network interface manually through command-line interface (CLI). Not to mention the fact that Ubuntu 19.10 is CLI-based only, thus requiring you to update, upgrade then install a desktop environment to have a user-friendly graphical user interface (GUI) for the OS.

So, save yourself some days of troubleshooting and proceed with Raspbian and make sure you can get your cluster to work properly. Once you are sure your cluster is up and fully-functioning, feel free to play around with other OS as the base-OS for your cluster.

## Install NOOBS

We must first format our microSD cards, copy NOOBS to each microSD card then install NOOBS.

### How-to Format SD Cards
Formatting an SD card depends on the type of operating system you are using. Whether you use Linux, Windows or Max is not the issue, the issue comes in the method on how to format the SD card which is different per operating system. Thus, for formatting steps refer to the Full Guide below.

For SD cards higher than 32GB which are considered SDXC cards instead of SD, please read  [SDXC Formatting](https://www.raspberrypi.org/documentation/installation/sdxc_formatting.md).

Formatting Tools:
- [SD Card Formatter](https://www.sdcard.org/downloads/formatter/)
- [FAT32 Format](http://www.ridgecrop.demon.co.uk/index.htm?guiformat.htm) (click on the GUI image to download)

Full Guide: https://www.raspberrypi.org/documentation/installation/noobs.md

### How-to Install NOOBS
1. Format your microSD card
1. Download [NOOBS](https://www.raspberrypi.org/downloads/noobs/)
1. Extract the contents of `NOOBS.zip` file
1. Copy extracted files onto the SD card that you just formatted
1. Insert your microSD card in your Raspberry Pi
1. Boot up your Raspberry Pi
1. For OS selection, pick __Raspbian__
1. Follow the installation instructions
1. Done

Full Guide: https://www.raspberrypi.org/documentation/installation/noobs.md

## Install Raspbian

## Software Upgrades

## Desktop Environment

## WiFi Network