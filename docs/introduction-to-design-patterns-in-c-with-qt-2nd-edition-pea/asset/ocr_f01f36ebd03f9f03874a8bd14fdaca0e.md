# 10.3 QSettings: Saving and Restoring Application State

Most desktop applications have a way for users to configure the settings. The settings/preferences/options need to be persistent. The mechanism for that is included with QSettings.

A QSettings must be initialized with an application name, organization name, and organization domain before it is used for the first time. This prevents settings from one application from accidentally overwriting those from another. If, however, the QApplication itself is set with this information, as shown in Example 10.7, the QSettings default constructor uses it.

```
EXAMPLE 10.7 src/widgets/mainwindow/mainwindow-main.cpp

#include "myapplication.h"
#include <QApplication>

int main(int argc, char ** argv) {
  QApplication app( argc, argv );
  app.setOrganizationName( "objectlearning" );
  app.setOrganizationDomain( "objectlearning.net" );
  app.setApplicationName( "mainwindow-test" );
  MyMainWindow mw;
  mw.show();
  return app.exec();
}
```

Now that the QApplication is initialized, you can create QSettings instances using the default constructor.

As you develop a new QMainWindow application, the first persistent settings you may want to save are probably the window size and position. You may also want to save the names of the most recent documents that were opened by the application.

QSettings manages persistent maps of key/value pairs. It is a QObject and uses something similar to QObject’s property interface, setValue() and value(), to set and get its values. It can be used to store any data that needs to be remembered across multiple executions.

The QSettings needs an organization name and an application name, but when you use the default constructor, QSettings gets those values from the QApplication. Each combination of names defines a unique persistent map that does not clash with settings from other-named Qt applications.