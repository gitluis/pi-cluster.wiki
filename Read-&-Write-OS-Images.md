<img src="https://image.flaticon.com/icons/svg/1088/1088537.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/2305/2305882.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/1126/1126863.svg" width="100px" height="100px"/>
<img src="https://image.flaticon.com/icons/svg/337/337931.svg" width="100px" height="100px"/>


# Read & Write OS Images

Operating system images are similar but different from zipped files. Similar because contents are "compressed" but different because an image cannot be extracted like a zip file.

It is worth mentioning that sometimes images can come in zip format. The reason for that is to compress the image even further and have a lighter file.


## Write Raspbian Images

1. Format your microSD card ([how-to](Formatting-SD-Cards))
1. Download [Raspberry Pi Imager](Formatting-SD-Cards#raspberry-pi-imager-downloads)
1. Install **Raspberry Pi Imager**
1. Open **Raspberry Pi Imager**
1. Click on `Choose OS`
1. Select between `Raspbian`, `Raspbian Lite`, and `Raspbian Full` images
    * Raspbian - A port of Debian with the Raspberry Pi Desktop **(recommended)**
    * Raspbian Lite - A port of Debian with NO desktop environment (command-line interface / terminal only)
    * Raspbian Full - A port of Debian with desktop and recommended applications
1. Click on `Choose SD Card`
1. Select your microSD card
1. Click on `Write`
1. Imager will start writing the image to the microSD card and verify its contents
1. Wait until finished


## Write Custom Images

//


## Read Images

1. Download [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
1. Open Win32 Disk Imager
1. Write the Image file destination path (blue folder to browse)
    * Make sure file name ends with ".img"
1. Select the Device (microSD drive)
1. Click on Read
1. Image will be stored in the folder location specified with the file name given
    * Example: `C:\Users\username\Desktop\your-image-file-name.img`