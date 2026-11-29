
## THE CYGWIN ENVIRONMENT

Cygwin is a set of utilities for the Windows operating system that provides a Linux-style command shell and associated programs. During installation, users can choose from a large number of standard packages, including compilers (gcc, g++), interpreters (Perl, Python, Ruby), networking utilities (nc, ssh), and many others. Once Cygwin has been installed, many programs written for use with Linux can be compiled and executed on Windows systems.

In some cases, file can distinguish variations within a given file type. The following listing demonstrates file's ability to identify not only several variations of ELF binaries but also information pertaining to how the binary was linked (statically or dynamically) and whether the binary was stripped or not.

```
idabook# file ch2_ex_*
ch2_ex.exe:                 MS-DOS executable PE  for MS Windows (console)
                            Intel 80386 32-bit
ch2_ex_upx.exe:             MS-DOS executable PE  for MS Windows (console)
                            Intel 80386 32-bit, UPX compressed
ch2_ex_freebsd:             ELF 32-bit LSB executable, Intel 80386,
                            version 1 (FreeBSD), for FreeBSD 5.4,
                            dynamically linked (uses shared libs),
                            FreeBSD-style, not stripped
ch2_ex_freebsd_static:      ELF 32-bit LSB executable, Intel 80386,
                            version 1 (FreeBSD), for FreeBSD 5.4,
                            statically linked, FreeBSD-style, not stripped
ch2_ex_freebsd_static_strip: ELF 32-bit LSB executable, Intel 80386,
                            version 1 (FreeBSD), for FreeBSD 5.4,
                            statically linked, FreeBSD-style, stripped
ch2_ex_linux:               ELF 32-bit LSB executable, Intel 80386,
                            version 1 (SYSV), for GNU/Linux 2.6.9,
                            dynamically linked (uses shared libs),
                            not stripped
ch2_ex_linux_static:        ELF 32-bit LSB executable, Intel 80386,
                            version 1 (SYSV), for GNU/Linux 2.6.9,
                            statically linked, not stripped
ch2_ex_linux_static_strip:  ELF 32-bit LSB executable, Intel 80386,
                            version 1 (SYSV), for GNU/Linux 2.6.9,
                            statically linked, stripped
ch2_ex_linux_stripped:      ELF 32-bit LSB executable, Intel 80386,
                            version 1 (SYSV), for GNU/Linux 2.6.9,
                            dynamically linked (uses shared libs), stripped
```

## STRIPPING BINARY EXECUTABLE FILES

Stripping a binary is the process of removing symbols from the binary file. Binary object files contain symbols as a result of the compilation process. Some of these symbols are utilized during the linking process to resolve references between files when creating the final executable file or library. In other cases, symbols may be present to provide additional information for use with debuggers. Following the linking process, many of the symbols are no longer required. Options passed to the linker can cause the linker to remove the unnecessary symbols at build time. Alternatively, a utility named `strip` may be used to remove symbols from existing binary files. While a stripped binary will be smaller than its unstripped counterpart, the behavior of the stripped binary will remain unchanged.

`file` and similar utilities are not foolproof. It is quite possible for a file to be misidentified simply because it happens to bear the identifying marks of some file format. You can see this for yourself by using a hex editor to modify the first four bytes of any file to the Java magic number sequence: CA FE BA BE. The `file` utility will incorrectly identify the newly modified file as compiled Java class data. Similarly, a text file containing only the two characters MZ will be identified as an MS-DOS executable. A good approach to take in any reverse engineering effort is to never fully trust the output of any tool until you have correlated that output with several tools and manual analysis.

## PE Tools

PE Tools^4 is a collection of tools useful for analyzing both running processes and executable files on Windows systems. Figure 2-1 shows the primary interface offered by PE Tools, which displays a list of active processes and provides access to all of the PE Tools utilities.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_43_0.png)

- 4. See `http://petools.org.ru/petools.shtml`.

From the process list, users can dump a process’s memory image to a file or utilize the PE Sniffer utility to determine what compiler was used to build the executable or whether the executable was processed by any known obfuscation utilities. The Tools menu offers similar options for analysis of disk files. Users can view a file’s PE header fields by using the embedded PE Editor utility, which also allows for easy modification of any header values. Modification of PE headers is often required when attempting to reconstruct a valid PE from an obfuscated version of that file.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_44_0.png)

## PEiD

PEiD^5 is another Windows tool whose primary purposes are to identify the compiler used to build a particular Windows PE binary and to identify any tools used to obfuscate a Windows PE binary. Figure 2-2 shows the use of PEiD to identify the tool (ASPack in this case) used to obfuscate a variant of the Gobot^6 worm.

![](img/a98e6704ce72da5cb46ef4ee9cbdae9a_44_1.png)

Figure 2-2: The PEiD utility

- 5. See http://peid.info/.
- 6. See http://securityresponse.symantec.com/security_response/writeup.jsp?docid=2003-112112-1102-99.

Many additional capabilities of PEiD overlap those of PE Tools, including the ability to summarize PE file headers, collect information on running processes, and perform basic disassembly.

## Summary Tools

Since our goal is to reverse engineer binary program files, we are going to need more sophisticated tools to extract detailed information following initial classification of a file. The tools discussed in this section, by necessity, are far more aware of the formats of the files that they process. In most cases, these tools understand a very specific file format, and the tools are utilized to parse input files to extract very specific information.

### nm

When source files are compiled to object files, compilers must embed information regarding the location of any global (external) symbols so that the linker will be able to resolve references to those symbols when it combines object files to create an executable. Unless instructed to strip symbols from the final executable, the linker generally carries symbols from the object files over into the resulting executable. According to the man page, the purpose of the *nm* utility is to “list symbols from object files.”

When *nm* is used to examine an intermediate object file (a .o file rather than an executable), the default output yields the names of any functions and global variables declared in the file. Sample output of the *nm* utility is shown below:

```
idabook# gcc -c ch2_example.c
idabook# nm ch2_example.o
                 U __stderrp
                 U exit
                 U fprintf
00000038 T get_max
00000000 t hidden
00000088 T main
00000000 D my_initialized_global
00000004 C my_uninitialized_global
                 U printf
                 U rand
                 U scanf
                 U srand
                 U time
00000010 T usage
idabook#
```

Here we see that *nm* lists each symbol along with some information about the symbol. The letter codes are used to indicate the type of symbol being listed. In this example, we see the following letter codes, which we will now explain:

- **U**: An undefined symbol, usually an external symbol reference.
- **T**: A symbol defined in the text section, usually a function name.
- **t**: A local symbol defined in the text section. In a C program, this usually equates to a static function.
- **D**: An initialized data value.
- **C**: An uninitialized data value.

**NOTE**: *Uppercase letter codes are used for global symbols, whereas lowercase letter codes are used for local symbols. A full explanation of the letter codes can be found in the man page for nm.*

Somewhat more information is displayed when **nm** is used to display symbols from an executable file. During the link process, symbols are resolved to virtual addresses (when possible), which results in more information being available when **nm** is run. Truncated example output from **nm** used on an executable is shown here:

```
idabook# gcc -o ch2_example ch2_example.c
idabook# nm ch2_example
          . __ >
          U exit
          U fprintf
080485c0 t frame_dummy
08048644 T get_max
08048860 t hidden
08048694 T main
0804897c D my_initialized_global
080489a8 B my_uninitialized_global
08049a80 b object.2
08048978 d p.o
          U printf
          U rand
          U scanf
          U srand
          U time
0804861c T usage
idabook#
```

At this point, some of the symbols (*main*, for example) have been assigned virtual addresses, new ones (*frame_dummy*) have been introduced as a result of the linking process, some (*my_initialized_global*) have had their symbol type changed, and others remain undefined as they continue to reference external symbols. In this case, the binary we are examining is dynamically linked, and the undefined symbols are defined in the shared C library. More information regarding **nm** can be found in its associated man page.
