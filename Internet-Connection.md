<img src="https://image.flaticon.com/icons/svg/2526/2526509.svg" width="100px" height="100px"/>


# Internet Connection

This section cover the how-to connect to the internet via Ethernet and WiFi (wireless).


## Ethernet Connection

Requirements:
* <img src="https://image.flaticon.com/icons/svg/361/361390.svg" width="20px" height="20px"/> Internet access (router)
* <img src="https://image.flaticon.com/icons/svg/403/403084.svg" width="20px" height="20px"/> An Ethernet cable

Steps to connect:
1. Make sure that your router is connected to the internet.
2. Connect one (1) Ethernet cable end to your Raspberry Pi and the other end to your router.
3. Access [https://github.com/gitluis/rpi-cluster](https://github.com/gitluis/rpi-cluster) through the web browser.
4. If page shows up, you have successfully connected your board to the internet.
5. If page _did not_ show up, check that your router is connected to the internet.
6. Done

Troubleshooting:
* [How to Fix Your Internet Connection: 15 Steps (with Pictures)](https://www.wikihow.com/Fix-Your-Internet-Connection)


## WiFi Connection

https://www.raspberrypi.org/documentation/configuration/wireless/desktop.md

Troubleshooting:
* [Rasp. Pi Foundation - Wireless connectivity](https://www.raspberrypi.org/documentation/configuration/wireless/README.md)


## Manual WiFi Setup

This section covers multiple ways that I have tried to setup WiFi manually on the Pi 4 Model B. Although these attempts were unsuccessful, sharing knowledge is key and you may know the answer. I only tried this because router was way far from where I was working 😄!

### WiFi Network
> Does not work properly yet.

An attempt to configure wireless network manually on Linux-based operating systems.

1. Scan wireless interfaces
```cli
sudo apt update
nmcli -f ALL dev wifi
```

2. Set up a DHCP network interface in `/etc/network/interfaces`
```
# wpa supplicant format
auto wlan0
iface wlan0 inet dhcp
    wpa-ssid <network ssid>
    wpa-psk <your wifi password or pre-shared key>
```
```
# iwconfig format
auto wlan0
iface wlan0 inet dhcp
    wireless-essid <network ssid>
    wireless-mode Managed
    wireless-key <your wifi password>
```

3. Bring network up/down or try restarting the network service
```cli
sudo ifconfig wlan0 down
sudo ifconfig wlan0 up
```
```cli
sudo service network-manager restart
```

Reference: https://linuxconfig.org/etcnetworkinterfacesto-connect-ubuntu-to-a-wireless-network

### WPA WiFi Network
> Does not work properly yet.

An attempt to configure WiFi Protected Access (WPA) based wireless network manually on Linux-based operating systems.

1. Scan networks
```cli
sudo iwlist wlan0 scan
```

2. Create config file
```cli
sudo touch /etc/wpa_supplicant/wpa_supplicant.conf
```

3. Generate an encrypted pre-shared key (psk)
```cli
wpa_passphrase "<network ssid>" >> /etc/wpa_supplicant/wpa_supplicant.conf
```

`wpa_supplicant.conf` example:
```conf
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<country-code-here>

network={
    ssid="network ssid"
    psk="encrypted pre-shared key"
    key_mgmt=WPA-PSK
}
```

Refer to [en.wikipedia.org/wiki/ISO_3166-1](https://en.wikipedia.org/wiki/ISO_3166-1) for your specific country code.

4. Re-configure the network interface
```python
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
wpa_cli -i wlan0 reconfigure
```

Reference: https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md