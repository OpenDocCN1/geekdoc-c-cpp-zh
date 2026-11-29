Many additional capabilities of PEiD overlap those of PE Tools, including the ability to summarize PE file headers, collect information on running pro-cesses, and perform basic disassembly.

# ## Summary Tools

Since our goal is to reverse engineer binary program files, we are going to need more sophisticated tools to extract detailed information following initial classification of a file. The tools discussed in this section, by necessity, are far more aware of the formats of the files that they process. In most cases, these tools understand a very specific file format, and the tools are utilized to parse input files to extract very specific information.

# ### nm

When source files are compiled to object files, compilers must embed informa-tion regarding the location of any global (external) symbols so that the linker will be able to resolve references to those symbols when it combines object files to create an executable. Unless instructed to strip symbols from the final executable, the linker generally carries symbols from the object files over into the resulting executable. According to the man page, the purpose of the *nm* utility is to “list symbols from object files.”

When *nm* is used to examine an intermediate object file (a .o file rather than an executable), the default output yields the names of any functions and global variables declared in the file. Sample output of the *nm* utility is shown below:

```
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
```

Here we see that *nm* lists each symbol along with some information about the symbol. The letter codes are used to indicate the type of symbol being