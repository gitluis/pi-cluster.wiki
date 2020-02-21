<img src="https://www.raspberrypi.org/app/uploads/2015/08/noobs.png"/>


# Installing NOOBS

This section provides a quick step-by-step procedure on how to install NOOBS Raspbian installer into a [microSD card](https://en.wikipedia.org/wiki/SD_card). For a full guide, refer to Raspberry Pi Foundation's [full guide here](https://www.raspberrypi.org/documentation/installation/noobs.md) on how to install NOOBS.

## How-to Install NOOBS

1. Format your microSD card ([how-to](Formatting-SD-Cards))
1. Download [NOOBS](https://www.raspberrypi.org/downloads/noobs/)
1. Extract the contents of `NOOBS.zip` file
1. Copy extracted files onto the SD card that you just formatted
1. Insert your microSD card in your Raspberry Pi
1. Boot up your Raspberry Pi
1. When in the OS selection menu, select **Raspbian**
1. Follow the installation instructions
1. Done

## Software Upgrades

After the OS is installed in your Raspberry Pi, both, hardware and software needs to be updated and possibly upgraded to any recent firmware and operating system updates (if any). Your Raspberry Pi will need to be connected to the internet via Ethernet or WiFi.

Open a Terminal window (Ctrl+Alt+T) and run the following commands to fully update and upgrade your Raspberry Pi.

```cli
sudo apt update -y
sudo apt full-upgrade -y
```