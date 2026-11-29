We appear to have narrowed the source of the file to a Linux system, which, given the abundance of available Linux distributions, is not saying much. Turning to strings we find the following:

```
```
GCC: (GNU) 4.5.1 20100924 (Red Hat 4.5.1-4)
```
```

Here the search has been narrowed to Red Hat distributions (or derivatives) that shipped with gcc version 4.5.1. GCC tags such as this are not uncommon in binaries compiled using gcc, and fortunately for us, they survive the stripping process and remain visible to strings.

Keep in mind that the file utility is not the be all and end all in file identification. The following output demonstrates a simple case in which file seems to know the type of the file being examined but for which the output is rather nonspecific.

```
```
$ file sample_file_3
sample_file_3: ELF 32-bit LSB executable, Intel 80386, version 1 (SYSV),
dynamically linked (uses shared libs), stripped
```
```

This example was taken from a Solaris 10 x86 system. Here again, the strings utility might be useful in pinpointing this fact.

# ### Creating Pattern Files

At this point you should have one or more libraries for which you wish to create signatures. The next step is to create a pattern file for each library. Pattern files are created using an appropriate FLAIR parser utility. Like executable files, library files are built to various file format specifications. FLAIR provides parsers for several popular library file formats. As detailed in FLAIR’s *readme.txt* file, the following parsers can be found in FLAIR’s *bin* directory:

+   - **plb.exe/plb**
+     Parser for OMF libraries (commonly used by Borland compilers)
+   - **pcf.exe/pcf**
+     Parser for COFF libraries (commonly used by Microsoft compilers)
+   - **pelf.exe/pelf**
+     Parser for ELF libraries (found on many Unix systems)
+   - **ppss.exe/ppss**
+     Parser for Sony PlayStation PSX libraries
+   - **ptmobj.exe/ptmobj**
+     Parser for TriMedia libraries
+   - **pomf166.exe/pomf166**
+     Parser for Kiel OMF 166 object files