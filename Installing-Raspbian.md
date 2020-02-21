<img src="https://www.raspberrypi.org/app/uploads/2015/08/raspbian.png"/>


# Installing Raspbian

Raspbian can be installed the same way you _write_ any other operating system image. For a full guide, refer to Raspberry Pi Foundation's [full guide here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) on how to install Raspbian.

## How-to Install Raspbian

1. Format your microSD card ([how-to](Formatting-SD-Cards))
1. Download an image of [Raspbian](https://www.raspberrypi.org/downloads/raspbian/)
1. Write image to microSD card (instructions above in [How-to Write OS Images](#How-to-Write-OS-Images))
1. Insert your microSD card in your Raspberry Pi
1. Boot up your Raspberry Pi
1. Done


## Software Upgrades

After the OS is installed in your Raspberry Pi, both, hardware and software needs to be updated and possibly upgraded to any recent firmware and operating system updates (if any). Your Raspberry Pi will need to be connected to the internet via Ethernet or WiFi.

Open a Terminal window (Ctrl+Alt+T) and run the following commands to fully update and upgrade your Raspberry Pi.

```cli
sudo apt update -y
sudo apt full-upgrade -y
```