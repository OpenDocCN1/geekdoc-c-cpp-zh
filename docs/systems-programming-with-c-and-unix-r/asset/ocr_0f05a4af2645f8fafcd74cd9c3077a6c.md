Other command line options can be used to extract files, add more files to the archive file, and perform a variety of other operations. Full details can be found within the man page for tar.

The tar program does not provide compression. Instead, it relies upon the gzip compression tool\(^2\) for postarchiving compression and decompression. For example:

```
ahover@video> ls -l
-rw-r--r-- 1 ahover fusion 10240 Oct 15 2008 dist.tar
-rw-r--r-- 1 ahover fusion 221 Oct 15 2008 main.c
-rw-r--r-- 1 ahover fusion 125 Oct 15 2008 Makefile
-rw-r--r-- 1 ahover fusion 171 Oct 15 2008 sqrt.c
-rw-r--r-- 1 ahover fusion 171 Oct 15 2008 sqrt.c
ahover@video> gzip dist.tar
ahover@video> ls -l dist.tar.gz
-rw-r--r-- 1 ahover fusion 485 Oct 15 2008 dist.tar.gz
ahover@video>
```

Note that the archive file was originally larger than even the sum of the contents of the individual files inside it. This is because of the metadata information described above.

Other example archive tools include PKZIP, WinZip, and winRar, which all include built-in compression. They are proprietary and have achieved a notable level of popularity. The .zip archive file format, whose specification is public domain, is also inherently supported by the MS Windows Explorer tool.

# 6.3.2 Packages

A package management system is a more advanced program distribution tool. A package file is similar to an archive file, but it contains additional information. It may describe how to compile or execute files extracted from the package file. It may describe how to install or organize files on a target system, where the exact destination of each file depends upon how the target system is configured. For example, if a target system contains an older version of a library file, but the older library file is needed by an already installed program, then the package installer may rename the extracted newer version of the library file so as to maintain versions for both programs. Typically, the dependency information for all programs installed by a package manager is kept in a local file on the target system. This file also typically contains history metadata about all the programs installed and their interdependencies.