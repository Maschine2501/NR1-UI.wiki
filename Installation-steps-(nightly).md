## 1st step:
### configure time(-zone) and update the package list
```
sudo dpkg-reconfigure tzdata

sudo apt-get update
```
## 2nd step:
### install Python 3.5.2
```
sudo apt-get install -y build-essential libc6-dev

sudo apt-get install -y libncurses5-dev libncursesw5-dev libreadline6-dev

sudo apt-get install -y libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev

sudo apt-get install -y libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev

wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tgz

tar -zxvf Python-3.5.2.tgz

cd Python-3.5.2

./configure

make -j4

sudo make install

cd

sudo rm -fr ./Python-3.5.2*
```

#### Check Python Version:
```
python3 --version

pip3 -v
```
#### If python3 != 3.5.2, set symlink:
```
alias python3=python3.5
```

## 3rd step:
### Update your default pip installation with:
```
sudo pip3 install -U pip

sudo pip3 install -U setuptools
```

## 4th step:
### install all dependencies
```
sudo apt-get install -y python3-dev python3-setuptools python3-pip libfreetype6-dev libjpeg-dev build-essential python-rpi.gpio libffi-dev libcurl4-openssl-dev libssl-dev

sudo pip3 install --upgrade setuptools pip wheel

sudo pip3 install socketIO-client

sudo pip3 install --upgrade luma.oled

sudo pip3 install gpiozero

sudo pip3 install psutil

sudo pip3 install pycurl

sudo pip install pcf8574
```

## 5th step:
### install NR1-UI
```
git clone https://github.com/Maschine2501/NR1-UI.git
 
chmod +x ~/NR1-UI/nr1ui-nightly.py

chmod +x ~/NR1-UI/Standby.py
 
sudo cp ~/NR1-UI/nr1ui-nightly.service /lib/systemd/system/

sudo cp ~/NR1-UI/Standby.service /lib/systemd/system/
 
sudo systemctl daemon-reload
 
sudo systemctl enable nr1ui-nightly.service

sudo systemctl enable Standby.service

reboot
```

## 6th step:
### profit!
-
-
-
## If something is wrong:
### check the journal!
```
sudo journalctl -fu nr1ui-nightly.service
```


