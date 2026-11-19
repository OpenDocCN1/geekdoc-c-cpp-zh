This section is for readers who use a computer with a *nix system installed.

The first step to prepare your computer for this book is to make sure that the full installation of Qt is available to you. This includes, in addition to the source and compiled library code, the Qt Assistant documentation system, program examples, and the Qt Creator program.

> # Qt SDK
> 
> The Qt SDK includes the Qt libraries, assistant, designer, and qtcreator, built for a particular compiler. It is recommended for a quick setup on your chosen development platform.

To see which (if any) version of Qt has already been installed on your system, start with the commands

```
which qmake
qmake -v
```

The output of the first command tells you where the qmake executable is located. If that output looks like this: bash: qmake: command not found, it is possible that

+   1. The “full” Qt (including development tools) is not installed.
+   2. It is installed, but your PATH does not include /path/to/qt/bin.
+   3. It is installed by your package manager as qmake-qt4, to avoid conflict with same-named executables from Qt3.

If you can run it, qmake -v provides version information. If it reports Using Qt version 4.x.y, use the which command to check whether these other Qt tools are available: moc, uic, assistant, designer, and qtcreator.

If all these executables are found and match versions, Qt is installed and ready to use.

If these tests indicate that you have an earlier version or no Qt installed, or that you are missing some components of Qt, then you need to build or install the latest release of Qt and select the Qt executables as defaults in your path.