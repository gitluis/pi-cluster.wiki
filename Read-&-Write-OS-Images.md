# Read & Write OS Images

Operating system images are similar but different from zipped files. Similar because contents are "packaged" but different because an image cannot be extracted like a zipped file.

You can flash an image with [balenaEtcher](https://www.balena.io/etcher/) or write an image with [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).

## Flash Images

1. Format your microSD card
1. Download [balenaEtcher](https://www.balena.io/etcher/)
1. Open balenaEtcher
1. Select the OS image
1. Select target drive (microSD drive)
1. Flash!
1. Done


## Write Images

1. Format your microSD card
1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
1. Open Win32 Disk Imager
1. Select the Image File (blue folder to browse)
1. Select the Device (microSD drive)
1. Click on Write
1. Done


## Read Images

1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
1. Open Win32 Disk Imager
1. Write the Image file destination path (blue folder to browse)
    - Make sure file name ends with ".img"
1. Select the Device (microSD drive)
1. Click on Read
1. Image will be stored in the folder location specified with thename given

Full Guide: https://www.raspberrypi.org/documentation/installation/installing-images/README.md