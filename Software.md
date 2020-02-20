# Software
Raspberry Pi is a small computers that needs an operating system (OS) to operate just like you may probably have a copy of Windows OS installed in your computer. There are multiple operating systems that you can install into your raspberry board, however, the official operating system for the Raspberry Pi is **Raspbian**.

<img src="https://www.raspberrypi.org/app/uploads/2016/09/origdesk.jpg" width="55%"/>

Raspbian is a Debian Buster linux-based distribution specifically designed and optimized for the low-performance hardware of the Raspberry Pi.

## Third-Party Operating Systems
There are other operating systems for the Raspberry Pi available for download at [raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/).

## I strongly recommend NOOBS or Raspbian
If you are new to this, go with NOOBS.
- [NOOBS](https://www.raspberrypi.org/downloads/noobs/) is an easy operating system installer for beginners.
- [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is an image of the Raspbian operating system in which the OS is already pre-installed.

## Why NOOBS or Raspbian and NOT a Third-Party OS?

In general, it seems third-party operating systems are slowly starting to support the new Raspberry Pi 4 Model B but not quite yet. So, I would rather go with the official OS.

I tried Ubuntu 19.10 (non-LTS) but since I could not reach my router through LAN (or ethernet cable), I had many issues trying to setup the wireless network interface manually through command-line interface (CLI). Not to mention the fact that Ubuntu 19.10 is CLI-based only, thus requiring you to update, upgrade then install a desktop environment to have a user-friendly graphical user interface (GUI) for the OS.

So, save yourself some days of troubleshooting and proceed with Raspbian and make sure you can get your cluster to work properly. Once you are sure your cluster is up and fully-functioning, feel free to play around with other OS as the base-OS for your cluster.

#

[<< Overclocking](Overclocking) | Software | [Install NOOBS >>](Install-NOOBS)