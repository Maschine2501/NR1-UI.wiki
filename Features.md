## Features of Maschine2501/NR1-UI:

* 4 Button Interface (Button function depends on "State" of the screen, e.g. playback, menu...)
* 1 Rotary with button (function also depends on "State")
* Playback Screen with Artist, Song, file-format, samplerate and bitdepth
* Standby-Screen with Time, Date and IP-Adress
* 3 Menu Screens (Media-Library, Playlists, Queue)
* Button-Layout-Icons on each Screen (depending on "State")
* Media-Library-Information Screen (Statistics about your Media-Library -> Artists, Albums, Songs, total Playtime)
* Boot and Shutdown Logo
* interaction with standby module ([hardware](https://github.com/Maschine2501/NR1-UI/wiki/Standby-Module)
* shutdown interaction with SIGNAL (SIGTERM)
* 8 LED's controlled by an PCF8574T (i2c gpio-extender) -> Cpu-load on 5 LED's, power-, play- and stere-indicator.
* IP adress is selected automaticaly (eth0 or wlan0)
* Playback-"progress bar"
* spectrum display -> "CAVA" is used to display a bargraph spectrum
* easy customization -> realized by a "config"-part at the beginning of the code
* compatible with ssd1306(i2c) and ssd1322(spi) oled displays
* versions without spectrum for ssd1322 and ssd1306 displays
* selectable if you use led's or not -> further selection: LED's by GPIO or i2c extender connected
* selectable if you use external standby equipment -> if so: automatic shutdown!
* All-in-one Version (for both: ssd1306 and ssd1322)
* Screen-Layouts -> selectable in line66 oledui.py
* Added an "Playback-Indicator-Icon" to the NowPlayingScreen
* moved all Layout related stuff to a config file, for more easy handling [(./config/ScreenConfig.py)](https://github.com/Maschine2501/NR1-UI/blob/master/config/ScreenConfig.py)
* Screen-Layouts are aviable
* Screen-Layouts are conviniently selectable in a dedicated Menu
* ssd1351 support
* st7735 support
* scrolling text in most screens
* Prevented code from error by checking mpd.conf for Cava output -> If not present rebuild mpd.conf -> restart
* improved stability of the code
* improved stability with plugin playback
* Albumart on Color Displays




* maybe more features will come... ^^

* Some bugs will (not often) happen. Will debug it soon.