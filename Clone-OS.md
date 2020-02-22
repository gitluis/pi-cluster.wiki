<img src="https://image.flaticon.com/icons/svg/2126/2126739.svg" width="100px" height="100px"/>


# Clone OS

We will use Raspbian for this quick-guide on how to install an operating system then clone that image to your microSD cards so that you don't have to install the OS over and over (5+ times).


## Install Raspbian

Refer to the [Installing Raspbian](Installing-Raspbian) page to install Raspbian into one of your microSD cards.

After you have successfully installed a clean-Raspbian image and also updated and fully-upgraded your OS, we need to do the following:
1. Turn off your Raspberry Pi properly with `sudo shutdown now`
1. Insert the microSD card into your laptop or computer (not the raspberry pi)
1. Read the Raspbian pre-installed image ([How-to Read Images](Read-&-Write-OS-Images#read-images))
1. Save the image as `raspbian-preinstalled-cluster.img`

## Clone Image

Essentially what we need to do here is clone image `raspbian-preinstalled-cluster.img` to the rest of your microSD cards. That way we avoid having to go through the OS installation steps more than once.

Now for each microSD card you have (excluding the one with Raspbian on it), we do the following:
1. Insert microSD card into your laptop or computer (not the raspberry pi)
1. Format the microSD card ([How-to Format SD Cards](Formatting-SD-Cards))
1. Write the `raspbian-preinstalled.img` to the microSD card ([How-to Write Images](Read-&-Write-OS-Images#write-images))

That's it, you are done!

