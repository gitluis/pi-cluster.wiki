<img src="https://image.flaticon.com/icons/svg/2004/2004693.svg" width="100px" height="100px"/>


# The Pi Network

The so called Local Area Network (LAN). In order for the cluster to communicate, we need to set up a LAN switch so that each Pi board knows where to send and receive data, commands, and output results.

* [Network Lookup Table](#network-lookup-table)
* [Assign a static IP address](#assign-a-static-ip-address)
* [Change Hostname](#change-hostname)
    * [Rename the hostname](#rename-the-hostname)
    * [Mapping the hostname](#mapping-the-hostname) 
* [Enable Secure Shell (SSH)](#enable-secure-shell-ssh)
    * [Enabling SSH via Terminal](#enabling-ssh-via-terminal)
    * [Enabling SSH via Desktop](#enabling-ssh-via-desktop)
    * [Enabling SSH via raspi-config](#enabling-ssh-via-raspi-config)

# Network Lookup Table

Let's enumerate each Pi and outline the network configuration we want to achieve below.

| Pi Number | Interface | IP Address    | Hostname |
|:---------:|:----------|:--------------|:---------|
|     1     | eth0      | 192.168.0.101 | master   |
|     2     | eth0      | 192.168.0.102 | worker2  |
|     3     | eth0      | 192.168.0.103 | worker3  |
|     4     | eth0      | 192.168.0.104 | worker4  |
|     5     | eth0      | 192.168.0.105 | worker5  |


# Assign a static IP address

To facilitate communication between the cluster, let's assign a static local IP address to each Raspberry Pi board on the network switch.

Edit file `/etc/dhcpcd.conf` and modify the following lines:
```conf
interface eth0
static ip_address=192.168.0.10X/24
```
Where `X` represents the Pi Number in the [Network Lookup Table](#network-lookup-table).

**Reminder**: You have to do this manually on each Raspberry Pi.


# 3. Change Hostname

Raspbian by default, sets the `hostname` of each Pi to `raspberrypi`. Such hostname is not mapped to the IP address given it can change via DHCP but since we assigned a static IP address we can map it. Mapping the hostname to the static IP will ease communication between the network.


## Rename the hostname

Edit file `/etc/hostname` and replace `raspberrypi` hostname with the new one for each Pi as specfied in the [Network Lookup Table](#network-lookup-table)
```cli
sudo nano /etc/hostname
```

**Reminder**: You have to do this manually on each Raspberry Pi.

By changing the hostname to `master` and `workerX` you will be able to distinguish them without having to remember their IP addresses.


## Mapping the hostname

To map all Pi's IP addresses to it's new respective hostname, edit file `/etc/hosts` and add the following:
```
192.168.0.101    master
192.168.0.102    worker2
192.168.0.103    worker3
192.168.0.104    worker4
192.168.0.105    worker5
```

**Reminder**: You have to do this manually on each Raspberry Pi.

All of your Raspberry Pi's must have each of their IP addresses mapped to their hostnames in the `/etc/hosts` file so that each Pi can fully communicate with each other.


# Enable Secure Shell (SSH)

SSH is disabled by default as of latest Raspbian versions. Thus, we need to enable it but first, you must change your default password.

To change your default password, simply open a terminal window and type in `passwd` then hit Enter. Type in your new password and confirm it. You can use the same password for all Pi's or a custom one per Pi, up to you.


## Enabling SSH via Terminal

Open a terminal window and type in
```cli
sudo systemctl enable ssh
sudo systemctl start ssh
```


## Enabling SSH via Desktop

1. Go to `Preferences` menu and open `Raspberry Pi Configuration`
1. Head over to the `Interfaces` tab
1. Select `Enabled` right next to `SSH`
1. Click `OK`
1. Start the service

## Enabling SSH via `raspi-config`

1. Open a terminal window and type in `sudo raspi-config`
1. Select `Interfacing Options`
1. Navigate to `SSH` and select it
1. Choose `Yes`
1. Select `Ok`
1. Choose `Finish`