<img src="https://image.flaticon.com/icons/svg/2004/2004693.svg" width="100px" height="100px"/>


# The Pi Network

The so called Local Area Network (LAN). In order for the cluster to communicate, we need to set up a LAN switch so that each Pi board knows where to send and receive data, commands, and output results.

### The Network

Let's enumerate each Pi and outline the network configuration we want to achieve below.

| Pi Number | Name    | Network Interface Name | IP Address    |
|:---------:|:--------|:-----------------------|:--------------|
|     1     | master  | eth0                   | 192.168.0.100 |
|     2     | worker1 | eth0                   | 192.168.0.101 |
|     3     | worker2 | eth0                   | 192.168.0.102 |
|     4     | worker3 | eth0                   | 192.168.0.103 |
|     5     | worker4 | eth0                   | 192.168.0.104 |


## Assign a static IP address

To facilitate communication between the cluster, let's assign a static local IP address to each of the Raspberry Pi board on the network switch. This you will have to do in every Pi (or OS).

Edit the `/etc/dhcpcd.conf` on each Raspberry Pi to uncomment and edit the following lines:
```conf
interface eth0
static ip_address=192.168.0.10X/24
```
Where `X` represents the Raspberry Pi number, e.g. `1`