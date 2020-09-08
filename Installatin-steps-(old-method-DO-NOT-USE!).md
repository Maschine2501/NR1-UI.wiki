# OLD METHOD DO NOT USE!

# 1st step:
## configure time(-zone) and update the package list
```
sudo dpkg-reconfigure tzdata

sudo apt-get update
```
# 2nd step:
## install Python 3.5.2
```
sudo apt-get install -y build-essential libc6-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev

wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz

tar -zxvf Python-3.5.2.tgz

cd Python-3.5.2

./configure

make -j4

sudo make install

cd

sudo rm -fr ./Python-3.5.2*
```

### Check Python Version:
```
python3 --version

pip3 -v
```
### If python3 != 3.5.2, set symlink:
```
alias python3=python3.5
```

# 3rd step:
## Update your default pip installation with:
```
sudo pip3 install -U pip

sudo pip3 install -U setuptools
```

# 4th step:
## install all dependencies
```
sudo apt-get install -y python3-dev python3-setuptools python3-pip libfreetype6-dev libjpeg-dev build-essential python-rpi.gpio libffi-dev libcurl4-openssl-dev libssl-dev git-core autoconf make libtool libfftw3-dev libasound2-dev cron libncursesw5-dev libpulse-dev libtool

sudo pip3 install --upgrade setuptools pip wheel

sudo pip3 install --upgrade luma.oled

sudo pip3 install psutil socketIO-client pcf8574 pycurl gpiozero readchar numpy
```

# 5th step:
## install Cava
```
git clone https://github.com/karlstav/cava.git

cd cava
```
### now we need to change the "sleep" value from 5 to 90 seconds.
### this prevents the Screen to freeze if there's no sound during playback (silent-parts in a song)
```
sudo nano cava.c
```
### now look in line 855 for this:   if (sleep < p.framerate * 5) {

### and change the line to this:     if (sleep < p.framerate * 90) {

### save the file (Ctrl.+X, Y, Enter)

```
./autogen.sh

./configure

make -j4

sudo make install
```

# 6th step:
## MPD configuration:

```
sudo nano /etc/mpd.conf 
```

### Add / replace the following lines under audio-output.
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

# 7th step:
## Cava/Fifo Configuration:

```
sudo nano ~/.config/cava/config   
```

### then add/change the following:

```
[general]

mode = normal

framerate = 20

bars = 64

lower_cutoff_freq = 40
higher_cutoff_freq = 20000

[input]

method = fifo
source = /tmp/mpd.fifo
; sample_rate = 44100
; sample_bits = 16

[output]

method = raw

channels = stereo

raw_target = /tmp/cava_fifo

data_format = ascii

ascii_max_range = 30

[smoothing]

gravity = 150

```
### save the file (Ctrl.+X, Y, Enter)

# 8th step:
## install Cava 2 (used for loudness-graph)

```
cd

git clone https://github.com/karlstav/cava.git /home/volumio/CAVAinstall

cd CAVAinstall

sudo nano autogen.sh
 ```
### In this file, change every a occurrence of "cava" to "cava2"
### the resulting content should look like this:
```
#!/bin/sh

if [ -d .git ]; then
  git describe --always --tags --dirty > version # get version from git
else
  echo 0.7.2 > version # hard coded versions
fi

libtoolize
aclocal
autoconf
automake --add-missing

CONFIGDIR=$XDG_CONFIG_HOME/cava2

if [ -z "$XDG_CONFIG_HOME" ]; then CONFIGDIR=$HOME/.config/cava2; fi

mkdir -p "$CONFIGDIR"
[ -f "$CONFIGDIR"/config ] || cp example_files/config "$CONFIGDIR"/config
```
### save the file (Ctrl.+X, Y, Enter)


### now we need to change the "sleep" value from 5 to 90 seconds.
### this prevents the Screen to freeze if there's no sound during playback (silent-parts in a song)
```
sudo nano cava.c
```
### now look in line 855 for this:   if (sleep < p.framerate * 5) {

### and change the line to this:     if (sleep < p.framerate * 90) {

### save the file (Ctrl.+X, Y, Enter)

```
./autogen.sh

./configure --prefix=/home/volumio/CAVA2

make -j4

sudo make install
```
# 9th step:
## Cava 2 / Fifo Configuration:

```
sudo nano ~/.config/cava2/config   
```

### then add / change the following:

```
[general]

mode = normal

framerate = 20

bars = 2

lower_cutoff_freq = 40
higher_cutoff_freq = 20000

[input]

method = fifo
source = /tmp/mpd2.fifo
; sample_rate = 44100
; sample_bits = 16

[output]

method = raw

channels = stereo

raw_target = /tmp/cava2_fifo

data_format = ascii

ascii_max_range = 32

[smoothing]

gravity = 150

```
### save the file (Ctrl.+X, Y, Enter)

```
cd

crontab -e
```
 
### -> Add the folowing line at the end (this will autostart cava @ each reboot): 

```
@reboot /usr/local/bin/cava

@reboot /home/volumio/CAVA2/bin/cava -p ~/.config/cava2/config
```
### save the file (Ctrl.+X, Y, Enter)

### now make a reboot:
```
reboot
```

# 10th step:
## install NR1-UI

```
git clone https://github.com/Maschine2501/NR1-UI.git
 
chmod +x ~/NR1-UI/nr1ui.py

sudo cp ~/NR1-UI/service-files/nr1ui.service /lib/systemd/system/

sudo systemctl daemon-reload
 
sudo systemctl enable nr1ui.service

sudo systemctl start nr1ui.service
```

# 11th step:
## profit!
-
-
-
# If something is wrong:
## check the journal!
```
sudo journalctl -fu nr1ui.service
```

## Start the service (the program):
```
sudo systemctl start nr1ui.service
```
## Stop the service (the program):
```
sudo systemctl stop nr1ui.service
```