identifier characters by default. Double-clicking the code cross-reference takes us to the program's procedure linkage table (.plt) entry for strncpy, as shown here:

```
```c
.plt:08049E90 _strncpy      proc near           ; CODE XREF: decoded5Fup
.plt:08049E90                        ; extract_int_argument+24up...
.plt:08049E90            jmp     ds:off_804D5E4
.plt:08049E90 _strncpy      endp
```
```

If instead we follow the data cross-reference, we end up at the corresponding .got entry for strncpy shown here:

```
```assembly
.got:0804D5E4 off_804D5E4 dd offset strncpy  ; DATA XREF: _strncpy+T
```
```

In the .got entry, we encounter another data cross-reference to the .strncpy function in the .plt section. In practice, following the data cross-references is the most reliable means of navigating from the extern section to the .plt section. In dynamically linked ELF binaries, functions are called indirectly through the procedure linkage table. Now that we have reached the .plt, we can bring up the cross-references to _strncpy (actually .strcpy) and begin to audit each call (of which there are at least two in this example). This process can become tedious when we have a list of several common functions whose calls we wish to locate and audit. At this point it may be useful to develop a script that can automatically locate and comment all interesting function calls for us. With comments in place, we can perform simple searches to move from one audit location to another. The foundation for such a script is a function that can reliably locate another function so that we can locate all cross-references to that function. With the understanding of ELF binaries gained in the preceding discussion, the IDC function in Listing 22-1 takes a function name as an input argument and returns an address suitable for cross-reference iteration.

```
```c
static getFuncAddr(fname) {
    auto func = LocByName(fname);
    if (func != BADADDR) {
        auto seg = SegName(func);
        /*what segment did we find it in*/
        if (seg == "extern") { /*Likely an ELF if we are in "extern"
            */First (and only) data xref should be from got
            func = DfirstB(func);
            if (func != BADADDR) {
                seg = SegName(func);
                if (seg != ".got") return BADADDR;
                /*Now, first (and only) data xref should be from plt
                func = DfirstB(func);
                if (func != BADADDR) {
                    seg = SegName(func);
                    if (seg != ".plt") return BADADDR;
                }
            }
        }
```
```