# Front- and backend integration
The frontend is written in python and the backend is a C shared library. How do they communicate? Through integrated python **`ctypes`** module.

When writing this program a purpose has been followed: the core should be independent from the UI, in order to reuse it in other contexts. Therefore a little trick in tying the two softwares has been used.

The `libv4lcapture.c` file wraps 