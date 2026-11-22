We see a command line window at the bottom where we can enter WinDbg commands. The first command we enter is to specify a download folder for symbol files needed to interpret OS binary data as shown in Picture x86.2.4. These files will be downloaded from Microsoft internet symbol server on demand when needed. This command is also featured on windbg.org page as was shown in Picture x86.2.1. Also after that we need to execute the command .reload to reload symbols from the symbol server if necessary.

![](bbox=[0.112, 0.213, 0.885, 0.782])

# Picture x86.2.4

We also need symbol files for our project to interpret binary data in our own executable file. Fortunately this symbol file which has .PDB file extension is located in the same folder where .EXE resides, and we don't need a command to specify its path here.