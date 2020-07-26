## 1st step:
---
### Install Volumio to an sd card

* download Volumio Image:
```
https://volumio.org/get-started/
```
*download "Win32Diskimager":
```
https://sourceforge.net/projects/win32diskimager/
->run it to install the software
```
* Insert the SD card into your SD card reader -> Note the drive letter assigned to the SD card. (You can see the drive letter in the left hand column of Windows Explorer, for example G:)
* Run Win32DiskImager utility.
* Select the downloaded Volumio image file
* In the device box, select the drive letter of the SD card. (Be careful to select the correct drive: if you choose the wrong drive you could destroy the data on your computer's hard disk!) 
* Click 'Write' and wait for the write to complete.
* Exit the imager and do NOT eject the SD card.

## 2nd step:
---
### Edit the config.txt
* Open your File-Explorer/File-Browser and open the SD-Card Folder, which is labled as "boot"
* There is a .txt file called "config.txt" -> open it with an texteditor.
* replace the content of the textfile with the code below:
```
initramfs volumio.initrd
gpu_mem=32
max_usb_current=1
dtparam=audio=on
audio_pwm_mode=2
disable_splash=1
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=87
hdmi_cvt 1024 600 60 6 0 0 0
hdmi_drive=1
dtparam=spi=on
dtparam=i2c1=on
dtparam=i2c_arm=on

include userconfig.txt
``` 
* save the file (with same name and folder!)
* In the SD-Card Folder "boot", create a new textfile without any letters in it.
* rename the textfile to "ssh" ("newtextfile.txt -> rename -> ssh)

## 3rd step:
---
### Boot the Raspberry Pi up and get PuTTy / KiTTy ready
* put sd-card in the raspberry, (connet it to a network) and let it boot
* download either PuTTy or KiTTy (ssh clients) 
* research on how to connect to a Raspberry using ssh [search](https://www.google.com/search?client=firefox-b-d&q=raspberry+connect+by+ssh) 
* log in to the Pi with ssh, standard user=volumio, standard pw=volumio

## 4th step:
---
### log in to the Web-UI and finish the "first start setup"
