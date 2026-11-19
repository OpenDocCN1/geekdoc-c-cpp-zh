# 7.2 Exercise: Installing Libraries

A number of examples in this book use classes found in libraries that were written for this book. The source code for these classes is available for download.9 API documentation is included, generated with Doxygen. In this exercise, you can see how to build and install some libraries.

Instructions for installing libraries on a *nix platform for use with the book examples follow. For help installing Qt and MySQL on Windows with MinGW, check the QtCentre Wiki.10

As we suggested in Section 7.1 and Section 7.1.2:

+   - Create a directory especially for your C++/Qt work; e.g., ~/op/projects/.
+   - Download src.tar.gz from the [dist] directory.11
+   - Unpack this tarball in the new directory. That should result in a libs directory with a number of subdirectories including libs/dataobjects and libs/customer.
+   - Examine the subdirs project file, named libs.pro, in the libs directory.
+   - It is designed to build the libraries and the tests.
+   - Feel free to comment out the libraries and tests you do not plan to use, but do not change the order of the libraries.
+   - Create a shell/environment variable named CPPLIBS that contains the absolute path of your new libs directory. For convenience, you can place the definition for this environment variable inside a shell script, as demonstrated in Example 7.3.

![](bbox=[0.071, 0.682, 0.125, 0.722])

# NOTE

If you decide to comment out a particular library directory in libs.pro, you should also comment out the corresponding test dir in libs/tests/tests.pro (or else the tests part of libs won't build).

Reminder: You can comment out any line in a project file by inserting the poundsign char # at the beginning of that line.

9 From our [dist] directory.
10 http://wiki.qtcentre.org/index.php?title=Building_the_QMYSQL_plugin_on_Windows_using_MinGW
11 The URL can be found in the “Bibliography.”