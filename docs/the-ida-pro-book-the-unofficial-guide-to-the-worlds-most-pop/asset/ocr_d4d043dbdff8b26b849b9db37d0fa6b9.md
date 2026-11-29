# Classification Tools

When first confronted with an unknown file, it is often useful to answer simple questions such as “What is this thing?” The first rule of thumb when attempting to answer that question is to *never* rely on a filename extension to determine what a file actually is. That is also the second, third, and fourth rules of thumb. Once you have become an adherent of the *file extensions are meaningless* line of thinking, you may wish to familiarize yourself with one or more of the following utilities.

# file

The *file* command is a standard utility, included with most *NIX-style operating systems and with the Cygwin¹ or MinGW² tools for Windows. *file* attempts to identify a file's type by examining specific fields within the file. In some cases *file* recognizes common strings such as `#!/bin/sh` (a shell script) or `<html>` (an HTML document). Files containing non-ASCII content present somewhat more of a challenge. In such cases, *file* attempts to determine whether the content appears to be structured according to a known file format. In many cases it searches for specific tag values (often referred to as “magic numbers”) known to be unique to specific file types. The hex listings below show several examples of magic numbers used to identify some common file types.

```
```
Windows PE executable file
00000000  4D 5A 90 00 03 00 00 00  04 00 00 00 FF FF 00 00  MZ..............
00000010  B8 00 00 00 00 00 00 00  40 00 00 00 00 00 00 00  ........@.......

JPEG image file
00000000  FF D8 FF E0 00 10 4A 46  49 46 00 01 01 00 60  ....JFIF....
00000010  00 60 00 00 FF DB 00 43  00 0A 07 07 08 07 06 0A  .`.....C........

Java .class file
00000000  CA FE BA BE 00 00 00 32  00 98 0A 00 2E 00 3E  .......2......>.
00000010  00 3F 09 00 40 00 41 08  00 42 00 43 00 44 0A  .?..@.A..B.C.D.
```
```

*file* has the capability to identify a large number of file formats, including several types of ASCII text files and various executable and data file formats. The magic number checks performed by *file* are governed by rules contained in a *magic file*. The default *magic file* varies by operating system, but common locations include */usr/share/file/magic*, */usr/share/misc/magic*, and */etc/magic*. Please refer to the documentation for *file* for more information concerning magic files.

+   1. See http://www.cygwin.com/.
+   2. See http://www.mingw.org/.
+   3. A magic number is a special tag value required by some file format specifications whose presence indicates conformance to such specifications. In some cases humorous reasons surround the selection of magic numbers. The 0xCAFEBABE magic number in MS-DOS executable file headers represents the initials of Mark Zbikowski, one of the original architects of MS-DOS, while the hex value 0xDEADBEEF, the well-known magic number associated with Java .class files, was chosen because it is an easily remembered sequence of hex digits.