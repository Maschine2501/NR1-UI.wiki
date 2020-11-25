
```
git clone https://github.com/Maschine2501/NR1-UI.git

bash NR1-UI/install.sh
```
## Please be patient! The installation takes some time!
### (on a raspberry pi 4 4GB around 30 minutes)

# Important! 
### If you have activated CAVA/Spectrum during Setup: 
### go to WebUI (volumio.local) -> settings -> playback -> change to another device, save and switch back to your desired playback device and save aggain.

## Now just do a reboot:
```
reboot
```
# Here you are, all installed ;)
---

## If you have noticed that Spectrum and Audio are not synchron:
### You need to adjust the Buffer_Time of MPD.
#### The Way for Audiostream is faster than the way to the screen, therfore you may need to buffer it.
#### Just edit the mpd.conf (restart afterwards...):
```
sudo nano /etc/mpd.conf
```
### After that, make a reboot


# You can re-do the configuration Process:
```
sudo bash NR1-UI/PreConfiguration.sh
```

## If something is wrong:
### check the journal!

#### For NR1UI:
```
sudo journalctl -fu nr1ui.service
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
sudo systemctl stop nr1ui.service
-or-
sudo systemctl stop cava1.service
-or-
sudo systemctl stop cava2.service
```

### Start the service (the program):
```
sudo systemctl start nr1ui.service
-or-
sudo systemctl start cava1.service
-or-
sudo systemctl start cava2.service
```