*Welcome to the v4lcapture wiki!*

# What is V4LCapture?

V4LCapture is a video capture and streaming software, built on top of [**Video4Linux2**](http://www.linuxtv.org/downloads/legacy/video4linux/API/V4L2_API/spec-single/v4l2.html), the standard Linux video capture stack. It is capable of viewing and streaming all of the peripherals that support this protocol, such as webcams and capture boards.

Streaming is achieved using UDP multicast technology: server streams to a predefined multicast IP, independently of wheter a client is connected or not. A large number of clients are able, this way, to connect without affecting server performance.

***

Well, technically speaking V4LCapture isn't a complete software: it is *a frontend* to **libv4lcapture**, a wrapper of the V4L2 specification mixed with ``ffmpeg`` programmatic integration (``libav[codec|format|util]`` integration).

So, V4LCapture - the frontend - is written in [**PyQt5**](https://www.riverbankcomputing.com/software/pyqt/download5) (Python *3* only) and lib4lcapture - the backend - is written in pure **ANSI C**.

Although mixed together in one project front- and backend are treated separately.