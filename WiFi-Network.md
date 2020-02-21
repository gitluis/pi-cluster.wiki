# WiFi Network

## Manual WiFi Setup

### WiFi Network
_NOT FULLY TESTED YET_. An attempt to configure wireless network manually.

Scan wireless interfaces

```python
sudo apt update
nmcli -f ALL dev wifi
```

Set up a DHCP network interface in `/etc/network/interfaces`


```python
# wpa supplicant format
auto wlan0
iface wlan0 inet dhcp
    wpa-ssid <network ssid>
    wpa-psk <your wifi password or pre-shared key>
```


```python
# iwconfig format
auto wlan0
iface wlan0 inet dhcp
    wireless-essid <network ssid>
    wireless-mode Managed
    wireless-key <your wifi password>
```

Bring network up/down


```python
sudo ifconfig wlan0 down
sudo ifconfig wlan0 up
```

Or try restarting the network service


```python
sudo service network-manager restart
```

Source: https://linuxconfig.org/etcnetworkinterfacesto-connect-ubuntu-to-a-wireless-network

### WPA-based WiFi Network
_DOES NOT FULLY WORKS YET_. An attempt to configure a wpa-based wireless network manually.

Scan networks


```python
sudo iwlist wlan0 scan
```

Create config file


```python
sudo touch /etc/wpa_supplicant/wpa_supplicant.conf
```

__Note:__ For your specific country-code, find it in [en.wikipedia.org/wiki/ISO_3166-1](https://en.wikipedia.org/wiki/ISO_3166-1).

Generate an encrypted pre-shared key (psk)


```python
wpa_passphrase "<network ssid>" >> /etc/wpa_supplicant/wpa_supplicant.conf
```

`wpa_supplicant.conf` example:


```python
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<country-code-here>

network={
    ssid="network ssid"
    psk="encrypted pre-shared key"
    key_mgmt=WPA-PSK
}
```

Re-configure the network interface


```python
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
wpa_cli -i wlan0 reconfigure
```

Source: https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md