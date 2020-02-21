<img src="https://image.flaticon.com/icons/svg/2422/2422428.svg" width="100px" height="100px"/>


# Hardware

Describe the following:
* Different Raspberry Pi's
* Cost & Specs


## Pi 4 Model B

* Broadcom BCM2711, Quad core Cortex-A72 (ARM v8) 64-bit SoC @ 1.5GHz
* 1GB, 2GB or 4GB LPDDR4-3200 SDRAM (depending on model)
* 2.4 GHz and 5.0 GHz IEEE 802.11ac wireless, Bluetooth 5.0, BLE
* Gigabit Ethernet
* 2 × micro-HDMI ports (up to 4kp60 supported)
* 4-pole stereo audio and composite video port
* H.265 (4kp60 decode), H264 (1080p60 decode, 1080p30 encode)
* OpenGL ES 3.0 graphics
* Micro-SD card slot for loading operating system and data storage
* 5V DC via USB-C connector (minimum 3A*)
* 5V DC via GPIO header (minimum 3A*)
* Power over Ethernet (PoE) enabled (requires separate PoE HAT)

You can find the full specification list at the Raspberry Pi official website [here](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/specifications/).


# Raspberry Pi Overclocking
**OVERCLOCK AT YOUR OWN RISK!**

## Overclocking Requirements
* CPU, RAM & USB Heatsinks
* Small Fan (mounted on top of raspberry pi)

**Note**: Heat sinks and fan "hats" may vary for each Raspberry Pi version.

## Pi Information & Overclocking Limitations

| Status      | CPU Speed       | GPU Speed     | Over Voltage |
|:------------|:----------------|:--------------|:-------------|
| Stock       | 1.5 GHz         | 500 MHz       | =1           |
| Overclocked | 2.147 GHz (max) | 750 MHz (max) | =6           |

## Overclocking

1. Connect your microSD card to a PC
2. Open file `boot/config.txt` inside the microSD
3. Modify the file by adding the following under your Raspberry Pi respective version:
```python
[pi4]
over_voltage=6
arm_freq=2000
gpu_freq=600
```

Truth is, you can start with `over_voltage=2` (+0.05 V) then increase it by a step of 1 until the Raspberry Pi boots up properly.

**Note:** Every `over_voltage` increase represents a voltage-load increase of $over\_voltage * 0.025V$. For instance, when `over_voltage=3`, total voltage load increases by 0.075 V.