<img src="https://image.flaticon.com/icons/svg/683/683866.svg" width="100px" height="100px"/>


# Install OS

We will install Raspbian operating system into all of our Raspberry Pi boards.

There are two different method(s) to accomplish this OS installation:
1. A clean install of Raspbian into each micro SD card (**recommended**)
2. Install Raspbian once then clone that image across your other SD cards


## Install Raspbian

Refer to the [Installing Raspbian](Installing-Raspbian) page to install Raspbian into one of your micro SD cards.

After you have successfully installed a clean-Raspbian image and also updated and fully-upgraded your OS, we need to do the following:
1. Turn off your Raspberry Pi properly with `sudo shutdown now`
1. Insert the micro SD card into your laptop or computer (not the raspberry pi)
1. Read the Raspbian pre-installed image ([How-to Read Images](Read-&-Write-OS-Images#read-images))
1. Save the image as `raspbian-preinstalled-cluster.img`

## Clone Image

Essentially what we need to do here is clone image `raspbian-preinstalled-cluster.img` to the rest of your microSD cards. That way we avoid having to go through the OS installation steps more than once.

Now for each micro SD card you have (excluding the one with Raspbian on it), we do the following:
1. Insert micro SD card into your laptop or computer (not the raspberry pi)
1. Format the micro SD card ([How-to Format SD Cards](Formatting-SD-Cards))
1. Write the `raspbian-preinstalled.img` to the micro SD card ([How-to Write Images](Read-&-Write-OS-Images#write-images))

That's it, you are done!


## Why clone now and NOT after the entire Pi setup is done?

Well, that is a good question. The reason for that is because even if we cloned the image of the Pi's operating system after networking, Hadoop and Spark are set, we would still need to manually edit the same exact files. Thus, there is no real value in cloning after all that.

Not to mention that by cloning at this stage, your operating system is completely working. Therefore if something doesn't work you always have a clean pre-installed image of your OS.