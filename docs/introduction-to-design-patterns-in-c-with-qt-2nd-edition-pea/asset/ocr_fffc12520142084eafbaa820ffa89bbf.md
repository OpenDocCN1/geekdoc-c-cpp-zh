There are (at least) two intentional reuse dependencies in this definition: ClassB and ClassD, so both #include directives are necessary. A forward declaration of ClassC is sufficient, however, because the class definition only uses a pointer to that class.

Dependency management is an important issue that is the subject of several articles and for which a variety of tools have been developed. Two open source tools are

+   • cinclude2dot,6 a Perl script that analyzes C/C++ code and produces a dependency graph.

+   • Makedep,7 a C/C++ dependency generator for large software projects that parses all source files in a directory tree and constructs a large dependency file for inclusion in a Makefile.

# 7.1.2 Installing Libraries

After a library has been written and tested, it is installed at the end of the build process in the directory specified by the qmake variable DESTDIR. For example, the project file for our dataobjects library contains the following relevant lines:

```
TEMPLATE = lib # Build this as a library, not an application
DESTDIR=$$(CPPLIB) # Place the compiled shared object code here
```

For library templates, qmake can generate a Makefile with the install target so that the command

```
make install
```

will, after a successful build, copy the library to some particular location. For example, on a *nix platform, you can add the following lines to the project file for dataobjects:

```
target.path=/usr/lib
INSTALLS += target
```

Then, provided that you have write access there, the command

```
make install
```

6 http://www.flourish.org/cinclude2dot/

7 http://sourceforge.net/projects/makedep