# Front- and backend integration
The frontend is written in python and the backend is a C shared library. How do they communicate? Through python built-in **`ctypes`** module.

A major purpose of this software was that the core should have been independent from the UI, in order to reuse it in other contexts. Therefore a little trick in tying the two softwares has been used.

## `libv4lcapture.c`
It wraps every usable function of the library, in a way that hides the complexity (structs, pointers and other user-defined components) and uses only primitive C types.

## `capture.wrapper`
This module detect the shared library and fine tune its functions to make them more pythonic.

# libv4lcapture tree
Tree is divided semantically: different files are equivalent to a different process in the application.

## `capture.c`
It contains functions which talk to the capture device via V4L2 `videodev2.h`.

The only assumption which is made throughout the library is that the capture device supports YUY2 (also called YUYV or yuyv422) pixel format, which is statistically always true.

## `h264.c`
It contains functions to create primary a H.264[yuv420p]/mpegts encoded stream out of data `capture.c` provides, through the ffmpeg libav[codec|format|utils] and libswscale integration.

It also provides functions to generate a RGB24 uncompressed data stream (useful to create the preview after).

## `util.c`
Utility functions, such as a `ioctl` wrapper, are found here.

## `error.c`
Provides a useful error and logging interface for `syslog`, with priority classes for the error message.

## `struct.h`
This is the only non obvious header file, because it defines both the capture struct `ctx` and the conversion struct `conv_ctx` and some other utility struct.

# V4LCapture tree
This tree also is divided semantically: there are three four modules `capture`, `ui`, `util` and `error`.

## capture

### wrapper
It wraps libv4lcapture functions through the `ctypes` module, making functions more pythonic in signature.

### thread
Handles the application capture thread, in which capture device and data structures are initialized and both preview and streaming data are fetched.

## ui

### window
Where the main UI is drawn. Name, icon, menus, preview and status bar are instantiated here.

### qtwidgets
Some extension to existing Qt widgets, such as: a Preview widget, to handle the capture preview, and some other dialogs like the static route, device choosing and preferences one.

## util
It contains some utility functions.

## error
Handles errors and has a log interface similar to the one into the libv4lcapture library for `syslog`.