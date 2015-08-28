# What's inside
This sotware provides three parts:
* V4LCapture: frontend
* libv4lcapture: backend
* `add_route`: a script to add a static route in order to use UDP multicast streaming

# Installation

## V4LCapture and libv4lcapture
Execute in a terminal (`$` means normal user and `#` means root user):

```console
$ ./configure [-d] [-p PREFIX]
$ make
# make install
```

## `add_route`
To install (`$` means normal user and `#` means root user):

```console
$ ./configure [-d] [-p PREFIX]
# make route
```

# Uninstallation and cleaning
Execute in a terminal (`$` means normal user and `#` means root user):

```console
# make uninstall
# make clean
```

# Quick and dirty cheatsheet
0. Open the application via the menu shortcut.
0. Press `Control` + `e` to add multicast static route on the right interface.
0. Go to `File`>`Preferences`>`Streaming` and set IP and port.
0. Press `Control` + `t` to enable streaming.

## View stream

### VLC
0. Open VLC.
0. Go to `Media`>`Open Newtwork Stream...` and enter `udp://@<choosen-ip>:<choosen-port>` and press `Play`.
0. Profit.

### ffplay
0. Open a terminal.
0. Digit `ffplay udp://<choosen-ip>:<choosen-port>` and press `Enter`.
0. Profit.

### mplayer
0. Open a terminal.
0. Digit `mplayer udp://<choosen-ip>:<choosen-port>` and press `Enter`.
0. Profit.

# UI Description

## Main window
The main window presents with a control preview over what the V4L2 device is capturing. The view generally tries to maintain the aspect ration of captured frames.
There is a status bar: messaged of what has been done appear on the left side, while streaming information (if available, therefore if streaming is enabled) appear on the right side.

## Menus
There are two menus: **File**, which is used to set/save/restore properties, choose device or enable streaming, and **About**, which provides link to this wiki and creator credits.

### File menu
* Save settings (`Control` + `s`): saves chosen device and preferences into a json file under `~/.v4lcapture.json`.
* Reset settings (`Control` + `r`): restore settings from line default.
* Streaming (`Control` + `t`): enables UDP multicast streaming to URL specified in preferences.
* Add static route (`Control` + `e`): add a static route to allow outgoing traffic to multicast IP.
* Change capture boards (`Control` + `Alt` + `b`): choose V4L2 device to use.
* Preferences (`Control` + `Alt` + `p`): set various preferences.
* Quit (`Control` + `q`): quit application.

#### Preferences window

##### Capture
* I/O Interface: choose between read/write functions or memory mapping (default and quicker setting).
* Frame per second: choose between one of the allowed fps values at which the device is capturing.
* Cropping: define a rectangular window to crop in terms of relative coordinates (top, bottom, width, height).
* Window size: define an output size in absolute coordinates (width, height).

##### Streaming
* Streaming address: choose multicast IP and port where to stream.
* Constant Rate Factor: H.264 CRF, lower number better quality.
* Container: choose a container muxing format to encapsulate H.264 frames.
* Preset: efficiency (at cost of time elapsed) of compression (depends on the computer hardware).
* Tune: tell H.264 the purpose of streaming (best option is quite always *zerolatency*)

### About menu
* Go to the wiki: open a browser window pointing to this wiki.
* DataSoft Srl: open a browser window pointing to creator website.
* About Qt: display used Qt libraries version.