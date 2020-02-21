<img src="https://i.pinimg.com/originals/a4/29/ff/a429ff063cbd4a5760c352cf98c51351.png" width="100px" height="115px"/>


# Installing Raspbian

Raspbian can be installed the same way you install any other operating system image.

1. Format your microSD card
1. Download an image of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)
1. Write image to microSD card (instructions above in [How-to Write OS Images](#How-to-Write-OS-Images))
1. Insert your microSD card in your Raspberry Pi
1. Boot up your Raspberry Pi
1. Done

Full Guide: https://www.raspberrypi.org/documentation/installation/installing-images/README.md

## Software Upgrades

After the OS is installed in your Raspberry Pi, both, hardware and software needs to be updated and possibly upgraded to any recent firmware and operating system updates (if any). Your Raspberry Pi will need to be connected to the internet via Ethernet or WiFi.

Open a Terminal window (Ctrl+Alt+T) and run the following commands to fully update and upgrade your Raspberry Pi.

```cli
sudo apt update -y
sudo apt full-upgrade -y
```