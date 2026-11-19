Here is the output of this program.

```
The first date is: Mon Apr 1 2002
Today's date is: Wed January 4, 2006
04/01/02 is earlier than 20060104
There are 1374 days between Apr 01, 2002 and 2006-01-04
Enter number of days to add to the first date : 1234
The first date was Mon Apr 1 2002
The computed date is Wed Aug 17 2005
First date displayed in longer format: Monday, April 01, 2002
```

# 3.3 QtCreator—An IDE for Qt Programming

QtCreator is a cross-platform, Integrated Development Environment (IDE) that has been designed to facilitate development of C++ applications that use Qt. As you would expect, it includes a good C++ code editor that provides smart code completion, context-sensitive help using the Qt Assistant facilities, error/warning messages as you type, and rapid code navigation tools. In addition, the Qt Designer, which enables drag and drop form layout and design, is fully integrated into QtCreator. QtCreator has a visual debugger and project build/management tools, plus some very handy code generation and navigation features. There are QtCreator tutorial videos available on YouTube.⁴

If you still want to use your favorite IDE, and that happens to be xcode, MS dev studio, or Eclipse, then you are in luck! You can download Qt integration packages that will give your favorite IDE similar features to those offered in QtCreator. QtCreator can be installed on Windows, Mac, and Linux platforms by downloading either a binary package or a source package from qt.nokia.com downloads.⁵ QtCreator is included in the Qt Software Development Kit (SDK), which includes Qt and everything else you need to start developing in Qt very quickly.

The project file used by QtCreator is the qmake .pro file. You can avoid the use of command-line tools entirely by creating and/or editing existing project files in QtCreator.

> > **NOTE**
> > By default, Qt Creator imports projects and builds in a shadow build directory. This means that intermediate files and the executable are placed not with the source, but somewhere else. Further, the program runs from that directory by default.

*http://www.youtube.com/view_play_list?p=22E601663DAF3A14
*http://qt.nokia.com/downloads