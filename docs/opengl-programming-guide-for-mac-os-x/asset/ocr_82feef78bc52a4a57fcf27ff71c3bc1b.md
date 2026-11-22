# OpenGL on the Mac Platform

You can tell that Apple has an implementation of OpenGL on its platform by looking at the user interface for many of the applications that are installed with Mac OS X. The reflections built into iChat (Figure 1-1) provide one of the more notable examples. The responsiveness of the windows, the instant results of applying an effect in iPhoto, and many other operations in Mac OS X are due to the use of OpenGL. OpenGL is available to all Macintosh applications.

OpenGL for Mac OS X is implemented as a set of frameworks that contain the OpenGL runtime engine and its drawing software. These frameworks use platform-neutral virtual resources to free your programming as much as possible from the underlying graphics hardware. Mac OS X provides a set of application programming interfaces (APIs) that Cocoa applications can use to support OpenGL drawing.

Figure 1-1 OpenGL provides the reflections in iChat

![](bbox=[0.18, 0.41, 0.7, 0.65])

This chapter provides an overview of OpenGL and the interfaces your application uses on Mac OS X to tap into it.

# OpenGL Concepts

To understand how OpenGL fits into Mac OS X and your application, you should first understand how OpenGL is designed.