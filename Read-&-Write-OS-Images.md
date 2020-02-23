<img src="https://image.flaticon.com/icons/svg/1088/1088537.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/2305/2305882.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/1126/1126863.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/337/337931.svg" width="100px" height="100px"/>


# Read & Write OS Images

Operating system images are similar but different from zipped files. Similar because contents are "compressed" but different because an image cannot be extracted like a zip file.

It is worth mentioning that sometimes images can come in zip format. The reason for that is to compress the image even further and have a lighter file.

Tools like [balenaEtcher](https://www.balena.io/etcher/) are able to read images off zipped files but for [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) you would have to extract the zip file contents (the image) to some location in your computer first.

Refer to Raspberry Pi Foundation's [full guide here](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) on how to download and write an image.


## Flash Images

1. Format your microSD card ([how-to](Formatting-SD-Cards))
1. Download [balenaEtcher](https://www.balena.io/etcher/)
1. Open balenaEtcher
1. Select the OS image
1. Select target drive (microSD drive)
1. Flash!


## Write Images

1. Format your microSD card ([how-to](Formatting-SD-Cards))
1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
1. Open Win32 Disk Imager
1. Select the Image File (blue folder to browse)
1. Select the Device (microSD drive)
1. Click on Write


## Read Images

1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
1. Open Win32 Disk Imager
1. Write the Image file destination path (blue folder to browse)
    * Make sure file name ends with ".img"
1. Select the Device (microSD drive)
1. Click on Read
1. Image will be stored in the folder location specified with the file name given
    * Example: `C:\Users\username\Desktop\your-image-file-name.img`