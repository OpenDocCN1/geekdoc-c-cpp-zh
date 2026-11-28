# 6.3.1 Archives

The most basic tool for program distribution is an archive. An archiving tool groups together a set of files into a single file called an _archive file_. An archive file contains the contents of all the individual files plus some _metadata_. The metadata usually details the sizes of the files, the last modified dates and times of the files, each file's path or subdirectory, and possibly additional information. An archive file also typically contains some parity or error checking content so that the validity of the files after unpackaging can be verified.

Most archive tools also include a lossless compression capability. As a file is added to the archive, it is compressed, so that the archive file takes up much less space than the sum of the original files. This is convenient for long-term storage as well as program distribution. Some archive tools rely upon external or postarchive compression, and therefore the entire archive file is compressed or decompressed in one step. This generally results in smaller archive files as the compression can search for redundancy across all individual files within the archive. However, it also tends to be slower to use because individual modifications or accesses to the archive must decompress and recompress the entire archive.

Example archive tools commonly found on a Unix system include ar and tar. The ar program is most commonly used for library files, placing multiple object code files into a single library file. The tar program is used more generically for almost any type of file. For example:

```
ahoover@video> ls
main.c  Makefile  sqrt.c
ahoover@video> tar cf dist.tar *
ahoover@video> ls
dist.tar  main.c  Makefile  sqrt.c
ahoover@video>
```

In this example, tar was used to create an archive file named dist.tar containing all files in the current directory. The contents of the archive file can be listed as follows:

```
ahoover@video> tar tf dist.tar
main.c
Makefile
sqrt.c
ahoover@video>
```