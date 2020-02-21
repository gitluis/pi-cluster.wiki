<img src="https://cloud.githubusercontent.com/assets/10035308/22178091/cf7ebdf8-dfe2-11e6-9d19-f7bd06cc7751.png" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/226/226772.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/888/888882.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/2/2235.svg" width="100px" height="100px"/>

# Software
Raspberry Pi is a small computer that needs an operating system (OS) to operate just like you may probably have a copy of Windows OS installed in your computer. An OS is also software that supports and performs the basic functions of a computer.

There are multiple operating systems that you can install into your raspberry board, however, the official operating system is [**Raspbian**](https://www.raspberrypi.org/downloads/raspbian/). Raspbian is a Debian-based Linux distribution specifically designed and optimized for the low-performance hardware of the Raspberry Pi.

<img src="https://www.raspberrypi.org/app/uploads/2016/09/origdesk.jpg" width="60%"/>

## Third-Party Operating Systems
Third-party OS for the Raspberry Pi are available for download at [raspberrypi.org/downloads](https://www.raspberrypi.org/downloads/).

## I strongly recommend NOOBS or Raspbian
If all of this is new to you, I encourage you to choose NOOBS.
- [NOOBS](https://www.raspberrypi.org/downloads/noobs/) is an easy operating system installer for beginners.
- [Raspbian](https://www.raspberrypi.org/downloads/raspbian/) is an image of the Raspbian operating system in which the OS is already pre-installed.

## Why NOOBS or Raspbian and NOT a Third-Party OS?

In general, it seems third-party operating systems are slowly starting to support the new Raspberry Pi 4 Model B but not quite yet. So, I would rather go with the official OS.

I tried Ubuntu 19.10 (non-LTS) but since I could not reach my router through LAN (or ethernet cable), I had many issues trying to setup the wireless network interface manually through command-line interface (CLI). Not to mention the fact that Ubuntu 19.10 is CLI-based only, thus requiring you to update, upgrade then install a desktop environment to have a user-friendly graphical user interface (GUI) for the OS.

So, save yourself some days of troubleshooting and proceed with Raspbian and make sure you can get your cluster to work properly. Once you are sure your cluster is up and fully-functioning, feel free to play around with other OS as the base-OS for your cluster.