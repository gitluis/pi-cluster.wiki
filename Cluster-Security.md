<img src="https://image.flaticon.com/icons/svg/719/719184.svg" width="100px" height="100px"/>


# Cluster Security

"The security of your Raspberry Pi is important. Gaps in security leave your Raspberry Pi open to hackers who can then use it without your permission." - [The Raspberry Pi Foundation](https://www.raspberrypi.org/documentation/configuration/security.md)

Here we take some extra-security measurements for our cluster to avoid any suspicious or unknown incoming traffic to our cluster and keep our cluster secured.

* [Change Pi default password](#change-pi-default-password)
* [Change default username](#change-default-username)
    * [Add new user](#add-new-user)
    * [Remove `pi` user](#remove-pi-user)
* [Key-based Authentication](#key-base-authentication)
* [Add Firewall](#)
* [Install `fail2ban`](#)


# Change Pi default password

The default password is `raspberry`.

Keep in mind you have a cluster, meaning more than one Raspberry Pi. Our recommendation is to construct something easy you will not forget as your password for each node. We will setup [key-based authentication](#key-based-authentication) later, thus your password may not need to be strong.

Open a new terminal window (`Ctrl+Alt+T`)
```cli
passwd
```

Follow the prompts.

**Reminder:** You will have to do this manually on each Raspberry Pi.


# Change default username

The default username is `pi`. You add another security layer to your Raspberry Pi by changing the default username so that nobody knows your username.

**Note(s):**
1. Although `root` is a user, you cannot login as `root` to your Raspberry Pi. That is why the user `pi` must use `sudo` or `su -` to perform commands with administrative privileges.
2. You will have to change the username manually on each Raspberry Pi.

## Add new user

Add new user
```cli
sudo adduser alice
```

Add new user to the `sudo` group
```cli
sudo usermod -a -G adm,dialout,cdrom,sudo,audio,video,plugdev,games,users,input,netdev,gpio,i2c,spi alice
```

Verify user belongs to the `sudo` group
```cli
sudo su - alice
```

If you are now `root`, then `alice` belongs to the `sudo` group, as expected.

A new home directory for `alice` will be created at `/home/alice`.


## Remove `pi` user

Close the `pi` process
```cli
sudo pkill -u pi
```

Delete `pi` user
```cli
sudo deluser -remove-home pi
```

**Note:** If you have data in `/home/pi/` make sure to move it somewhere else before running the command above.


# Key-based Authentication

We learned about SSH Keys in section [Generate SSH Keys](The-Pi-Network#generate-ssh-keys).

Since we have already created keys for each node in the cluster and they can communicate with each other we simply need to enforce authentication through key-pairs only.


## Disable Password Login 

Edit `/etc/ssh/sshd_config` file
```cli
sudo nano /etc/ssh/ssh_config
```

Modify the following lines to `no`
```text
ChallengeResponseAuthentication no
PasswordAuthentication no
UsePAM no
```

Save the file.

Reboot the system
```cli
shutdown -r now
```