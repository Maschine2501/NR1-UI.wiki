
```
git clone https://github.com/Maschine2501/NR1-UI.git

sudo chmod +x NR1-UI/install38conf.sh

bash NR1-UI/install38conf.sh
```
## Please be patient! The installation takes some time!
### (on a raspberry pi 4 4GB around 30 minutes)

## Now just do a reboot:
```
reboot
```
# Here you are, all installed ;)
---

# If your have a noticed that Spectrum and Audio are not synchron:
## You need to adjust the Buffer_Time of MPD.
### The Way for Audiostream is faster than the way to the screen, therfore you may need to buffer it.
### Just do:
```
sudo bash NR1-UI/mpd-buffertime.sh
```
### After that, make a reboot

### Sometimes it comes to a Failure Notification:
```
Job for mpd.service failed. See 'systemctl status mpd.service' and 'journalctl -xn' for details.
```
### ... Nothing to worry about, just do a reboot.


# If you changed the Audio-Output in Volumio after the Installation of NR1-UI, the whole mpd.conf is overwritten.
## -> In this case you have to do this:
```
sudo bash NR1-UI/mpd.sh

sudo bash NR1-UI/mpd-buffertime.sh

reboot
```

# You can re-do the configuration Process:
```
sudo bash NR1-UI/PreConfiguration.sh
```









## If something is wrong:
### check the journal!

#### For NR1UI:
```
sudo journalctl -fu nr1ui38-conf.service
```
#### For Cava1:
```
sudo journalctl -fu cava1.service
```
#### For Cava2:
```
sudo journalctl -fu cava2.service
```

### Stop the service (the program):
```
sudo systemctl stop nr1ui38-conf.service
-or-
sudo systemctl stop cava1.service
-or-
sudo systemctl stop cava2.service
```

### Start the service (the program):
```
sudo systemctl start nr1ui38-conf.service
-or-
sudo systemctl start cava1.service
-or-
sudo systemctl start cava2.service
```