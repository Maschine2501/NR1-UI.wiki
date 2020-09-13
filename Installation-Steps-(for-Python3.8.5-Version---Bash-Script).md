
```
git clone https://github.com/Maschine2501/NR1-UI.git

sudo chmod +x NR1-UI/install38.sh

sudo bash NR1-UI/install38.sh
```
## Please be patient! The installation takes some time!
### (on a raspberry pi 4 4GB around 30 minutes)

```
sudo nano /etc/mpd.conf
```
### Add the following line "buffer_time     "1200000"" under audio-output, don't alter anything else!
### The value buffer_time is new and fixes the latency issue of the spectrum.
### Maybe you need to fine tune here later.

### 1200000 = 1200000 Microseconds = 1.2 seconds

```
audio_output {
                type            "alsa"
                name            "alsa"
                device          "hw:1,0"
                buffer_time     "1200000"
                dop                     "no"




}
```
### add this lines at the end of the file:
```
audio_output {

    type     "fifo"

    name     "my_fifo"

    path     "/tmp/mpd.fifo"

    format   "44100:16:2"

}
audio_output {

    type     "fifo"

    name     "my_fifo2"

    path     "/tmp/mpd2.fifo"

    format   "44100:16:2"

}
```
### save the file (Ctrl.+X, Y, Enter)
```
sudo service mpd restart
```
## Now just do a reboot:
```
reboot
```



## If something is wrong:
### check the journal!

#### For NR1UI:
```
sudo journalctl -fu nr1ui38.service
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
sudo systemctl stop nr1ui38.service
-or-
sudo systemctl stop cava1.service
-or-
sudo systemctl stop cava2.service
```

### Start the service (the program):
```
sudo systemctl start nr1ui38.service
-or-
sudo systemctl start cava1.service
-or-
sudo systemctl start cava2.service
```