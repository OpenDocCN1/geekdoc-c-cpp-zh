Sources for Linux and OS X can be found here:

ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.2.tar.gz

See Daniel's blog post for specific commands to configure your sources. The key to proper configuration is the following command-line parameter:

```
```
-qtnamespace QT
```
```

This parameter causes the Qt sources to be wrapped in the Qt namespace. In order to build any Qt-related plug-ins on Windows, you will need link libraries (.lib files) for each Qt library that you utilize in your plug-in. While IDA ships with a number of dynamic link libraries for Qt (see <IDADIR> for a complete list), the SDK ships with a very limited number of Qt link libraries for Windows (notably QtCore4 and QtGui), which may be found in <SDKDIR>/lib/x86_win_qt. If you need additional link libraries, you will need to link against the libraries that you build yourself from the Qt sources. On Linux and OS X, you can link directly with the Qt libraries that ship with IDA. On Linux, these can be found in <IDADIR>; on OS X these can be found in <IDADIR>/idaq.app/Contents/Frameworks. Note that linking against Qt libraries that don't ship with IDA will make your plug-in somewhat less portable, unless you also distribute those libraries along with your plug-in.

When configuring your Qt plug-in projects, make sure that your *qmake* project file contains the following configuration directive:

```
```
QT_NAMESPACE = QT
```
```

IDA defines a number of functions for safer string handling within the SDK. These include functions such as `qstrlen` and `qsprintf`, which have long been part of the SDK. With the move to a Qt-based GUI, this leads to problems because Qt also defines several functions named the same as those provided by IDA. The IDA functions reside in the global namespace, while the Qt functions reside in the Qt namespace. The IDA versions of such functions can be called by explicitly referencing the global namespace as shown here:

```
```
unsigned int len = ::qstrlen(myString);
```
```

Should you need a parent widget for any widgets that you are creating in your plug-in, the following statement will obtain a pointer to *idaq's* top-level application window:

```
```
QWidget *mainWindow = QApplication::activeWindow();
```
```

This invokes a static method within Qt's `QApplication` class that returns the widget pointer for the sole `QApplication` object in any Qt application.

For more information on configuring your plug-ins to use Qt, refer to Daniel's blog post. Additionally, the `qwindow` plug-in sample that ships with IDA's SDK provides an example of a plug-in that makes use of Qt. Specifically