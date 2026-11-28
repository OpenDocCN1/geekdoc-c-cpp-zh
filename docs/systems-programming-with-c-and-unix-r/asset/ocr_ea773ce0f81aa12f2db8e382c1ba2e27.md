# 8.1.2 Library Files

A library file contains the actual code for the functions in the library. During compiling, we must link to the library file to bring the code together with our own, to make the executable program. In the example at the beginning of section 8.1, we used the command line argument -lm while compiling to tell the compiler to link to the m file, which is the math library file. But where is this m file, and what exactly is inside it?

On a Unix system, library files are typically stored in /usr/lib. Unix systems use the following convention for naming library files: they begin with the letters lib and have a filename suffix of .a. The only part of a library filename that is unique lies in between these parts. Thus, the math library file, which we called m when compiling, is actually named libm.a on the system. We can find it as follows:

```
ls -l /usr/lib/libm.a
-rw-r--r-- 1 root root 3092430 Sep 4 2001 /usr/lib/libm.a
```

Notice that the file is fairly large, about 3 MB (file size will vary from system to system). This shows that there is quite a bit of code in the library file. The math library contains dozens of functions, some of which are quite complex.

On an MS Windows system, library files have no fixed prefix, but they do all end with either the .lib or .dll suffix. They may be found in several directories, including C:\Winnt\system32, C:\Winnt\system, and a \lib subdirectory installed as part of a compiler (for the MS Visual C compiler, this would be C:\Program Files\Microsoft Visual Studio\VC98\lib).

When linking, a compiler knows to look for library files in the standard directories, usually defined when the compiler is installed. It is also aware of any naming conventions, such as expanding m to libm.a. However, some library files may be stored in nonstandard directories. For example, a new library may be added to a system and stored in its own folder to make maintenance of the library easier. The X library is commonly stored in /usr/X11R6, with subdirectories for its include (/usr/X11R6/include) and library (/usr/X11R6/lib) files. In order to link with that library, we must tell the compiler to look in that directory, in addition to the standard directories, when looking for library files:

```
gcc -o xprog1 xprog1.c -lX11 -L/usr/X11R6/lib
```

The command line argument -L/usr/X11R6/lib tells the compiler to add the path /usr/X11R6/lib to the set of directories in which to find library files.