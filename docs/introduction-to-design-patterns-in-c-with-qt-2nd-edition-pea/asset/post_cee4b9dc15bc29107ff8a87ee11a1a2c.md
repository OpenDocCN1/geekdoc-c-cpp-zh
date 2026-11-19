

> > **TIP**
> > If you have a four-core processor, try typing
> > 
> > make -j 4
> > 
> > and the compiler will run four compile processes simultaneously, taking full advantage of your extra cores.

In the final step, make install copies the executables and headers into another location from the unzipped tarball source tree. If you are installing in a common location, you need to be root to do this.

## Checking Qt's Installation

> > **TIP**
> > After installation, type the command qmake -v to determine which version of qmake is found by your shell. For systems that have more than one version installed, this is especially important to do.

```
[ezust@stan ~/home/ezust> which qmake
which qmake
/usr/local/Trolltech/QtSDK/Desktop/Qt/473/gcc/bin/qmake
[ezust@cerberus] /home/ezust> qmake -version
QMake version 2.01a
Using Qt version 4.7.3
in /usr/local/Trolltech/QtSDK/Desktop/Qt/473/gcc/lib
```

## Environment Variables

After installing, check your environment variables, and make sure that your PATH contains proper references to the installed Qt.

> > **TIP**
> > The bash command env displays the current values of all your environment variables. Environment variables are discussed and used in Section 7.2.

Example E.2 shows how you can set the values of environment variables with bash, but the actual values depend on where the files are located on your system.

```
EXAMPLE E.2 /bin/qt.sh

# Using the Qt SDK 1.1
# None of the variables below are required by Qt
# I just like having variables pointing to these locations for easy access:
export QTSDK=/opt/qt/$SDK
export QTCREATOR=$QTSDK/QtCreator
export QTDIR=$QTSDK/Desktop/Qt/4.7.3/gcc
export QTRSC=$QTSDK/QtSources/4.7.3

# make sure SDK's qmake and qtcreator are found first in the path:
export PATH=$QTDIR/bin:$QTCREATOR/bin:$PATH

# Location of your shared libraries:
export CPPLIBS=~/cs331/projects/libbs

# Where to search for shared object libraries at runtime:
export LD_LIBRARY_PATH=$CPPLIBS
```

## E.2 C++/Qt Setup: Win32

There are 2 versions of Qt available on Win32 platforms:

- 1. The mingw edition, built for g++ from MinGW^4 (the Minimalist GNU for Windows), can be downloaded and used for free with open source projects.
- 2. The Microsoft Visual C++ version, built for a Microsoft compiler such as Microsoft Visual Studio 2008.

Installing either edition is easy: The Win32 installer guides you through the process, registers extensions, and sets environment variables for you.

> TIP
> If you do not already have a compiler or IDE installed, then you can install the Qt SDK, which includes the libraries, mingw compiler, and QtCreator in one bundle.

After Qt is installed, you should click

```
Start -> Programs -> Qt by Nokia -> Build debug symbols
```

This may take a couple of hours.

Next, open a shell window by clicking

```
Start -> Programs -> Qt by Nokia -> Command Prompt
```

Now you can run qmake -v from the command prompt to see the currently installed version of Qt.

qmake, assistant, designer, qtdemo, qtconfig, g++, and make (or nmake if you use MS Developer Studio) should be findable in your search path now.

Try the qtdemo, also available from the Start menu.

## E.3 C++/Qt Setup: Mac OSX

- 1. Install xcode from Developer.apple.com.5
- 2. Install qtsdk from qt.nokia.com.6
- 3. Run qtcreator from previously installed qtsdk.

## QMAKESPEC

- qmake creates xcode projects by default instead of makefiles.
- Use qmake -spec macx-g++ to generate a command line Makefile.
- Put CONFIG -= app_bundle in your .pro file to avoid creating an executable deep in the MacOS app directory structure.
- If you installed make with fink, read the assistant documentation on how to rebuild/set up your Qt environment properly.

## Bibliography

### C++ References

[Stroustrup97] _The C++ Programming Language_. Special Edition. Bjarne Stroustrup 1997. Addison Wesley. 0-201-70073-5.

[Meyers] _Effective C++_. Scott Meyers. 1999-2005. Addison Wesley Professional Software Series. 0321334876.

[Morris06] "The C++ Interpreter Pattern for Grammar Management" Stephen Morris. 2006. informit.com.

### Qt References

[Blanchette08] _C++ GUI Programming with Qt 4_. Jasmin Blanchette and Mark Summerfield. Second Edition. 2008 Prentice Hall.

- [Summer11] Advanced Qt Programming. Mark Summerfield. 2011. Prentice Hall.
- [Thelin07] Foundations of Qt Development. Johan Thelin. 2007. Apress.com.
- [Molmentin06] The Book of Qt 4. Daniel Molmentin 2006. No Starch Press.
- [kdestyle] “KDE Style Guidelines.” Coding Style.kde.org.
- [qtrastyle] “Designing Qt-Style C++ APIs.” Matthias Ettrich. 2005. Trolltech.
- [qtrapistyle] “Qt Coding Style” Community Project. 2010. Trolltech.
- [qttestlib] “Writing Unittests for Qt 4 and KDE4 with QtTestLib.” Brad Hards. 2005. developer.kde.org

### OOP References

- [Buschmann96] Pattern-Oriented Software Architecture. First Edition. Frank Buschmann, Regine Meunier, Hans Rohnert, Peter Sommerlad, and Michael Stal. 1996. John Wiley & Sons. 0-471-95869-7.
- [Fowler04] UML Distilled. Third Edition. Martin Fowler. 2004. Addison Wesley. 0-321-19368-7.
- [Gamma95] Design Patterns: Elements of Reusable Object-Oriented Software. Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides. 1995. Addison-Wesley 0-201-63361-2.
- [Koenig95] Patterns and Antipatterns. Andrew Koenig. 1995. Journal of Object-Oriented Programming 8(1) pgs 46-48.
- [Martin98] Pattern Languages of Program Design 3. Robert C. Martin, Dirk Riehle, and Frank Buschmann. 1998. Addison-Wesley, pgs 293-312. 0-201-31011-2.

### Docbook References

- [docbook] Docbook: The Definitive Guide. Norman Walsh. 2006. O'Reilly Associates.
- [docbookxsl] Docbook XSL: The Complete Guide. Bob Stayton. 2005. SageHill Enterprises.

- ¹ http://techbase.kde.org/Policies/Kdelibs_Coding_Style
- ² http://doc.trolltech.com/qq/qq13-apis.html
- ³ http://qt.gitorious.org/qt/qt/wiki/CodingStyle
- ⁴ http://developer.kde.org/documentation/tutorials/writingunittests/writingunittests.html
- ⁵ http://www.docbook.org/tdg/en/html/docbook.html
- ⁶ http://www.sagehill.net/docbookxsl/

### Miscellaneous References

- [xhtml3c] “w3c Recommendation: XHTML 1.0 The Extensible HyperText Markup Language.” 2005. W3C (World Wide Web Consortium).⁷
- [dist] The web accessible site from which you can download example source code and other useful resources: http://informit.com/title/9780132826457
- [Fried98] Mastering Regular Expressions. Second Edition. Jeffrey Friedl. 1998. O’Reilly. 1-56592-257-3.
- [Rehman03] The Linux Development Platform. Rafeq Ur Rehman. Christopher Paul. 2003. Prentice Hall. 0-13-009115-4.
- [Guzdial07] Introduction to Computing & Programming with Java, A Multimedia Approach. Mark Guzdial and Barbara Ericson. 2007. Prentice Hall. 0-13-149698-0.

## Symbols

... (ellipsis), in variable-length argument lists, 162-163

<< operator, overloading, 9

>> operator, overloading, 9-10

### A

abstract base classes, derivation from, 184-188

abstract factories, importing with, 495-498

Abstract Factory design pattern, 482, 483-487

abstract table models, standard table models versus, 414-421

accept() slot (QDialog class), 309

access specifier, 71-74, 169, 644. See also scope

accessibility versus, 72

accessing memory. See memory access

accessing properties via QVariant class, 386-389

actions

exercises, 334-336

menus and, 327-336

toolbars and, 329-333

addDockWidget() function, 337

address of operator (&), 54-57

addSpacing() function, 302

addStretch() function, 302

addStrut() function, 302

addWidget() function, 299

aggregates, 206-210

aggregation by pointer, 309-311

aggregation by value, 130

AJAX (Asynchronous JavaScript And XML), 248

algorithms, generics and, 362-364

aliases for namespaces, 613

for operators, 553

alternative versions on Debian systems, symbolic links to, 697

ampersand (&), reference variables and, 61

anchoring characters in regular expressions, 442

anonymous namespaces, 613-614

ANSI C++ typecasts, 574-580

const_cast operator, 575-578

dynamic_cast operator, 587-589

reinterpret_cast operator, 578-579

static_cast operator, 575-577

antiPatterns, 254-257

API (Application Programming Interface), 247

Application Programming Interface (API), 247

application streaming and restoring, 339-341

applications. See also QApplication class

definition of, 236

interactive applications, event loop and, 272-273

QMainWindow class, 326-327

actions and menus, 327-336

application state, 339-341

clipboard and data transfer, 341-343

dock windows, 337-338

exercises, 334-336, 352-353

internationalization, 351-352

undo capability, 343-351

apt-cache program, 694, 696

apt-get program, 694-696

apt system, 694-697

aptitude program, 694, 696-697

argcToString() function, 201

ArgumentsList class, 200-204

arguments

command-line arguments, parameters

arithmetic operations, 46-50, 626-627, 629-630

arithmetic operators, 553

