```
# don't place executables in an app bundle on mac os
# this also permits console apps to work on the mac
mac {
    CONFIG -= app_bundle
}

# Open a console for stdin, stdout, and stderr Windows:
win32 {
    CONFIG += console
}
}
```

**NOTE**
**CONFIG += console (for MSVC Users)**

The line `CONFIG += console`, only necessary on Windows platforms, tells the compiler to build a "console" application, which can interact with the user via standard input/output streams. If you use MS Dev studio, this is equivalent to selecting Project Properties - Configuration Properties - Linker - System - Subsystem - Console. Without this option, you will not see messages to qDebug(), stdout, or stderr.

**NOTE**
**CONFIG -= app_bundle (for Mac OSX)**

For console apps on the Mac, you can prevent the creation of an "app bundle" that places your executable in a subdirectory by adding the line `CONFIG -= app_bundle` in your project file. That will also permit interactions with standard I/O. You can then use the command line `qmake -spec macx-g++` to produce a Makefile. The command `make` can then produce a single executable for your app.

# 1.6.1 #include: Finding Header Files

The three ways to #include a library header file are

```
#include <headerFile>
#include "headerFile"
#include "path/to/headerFile"
```