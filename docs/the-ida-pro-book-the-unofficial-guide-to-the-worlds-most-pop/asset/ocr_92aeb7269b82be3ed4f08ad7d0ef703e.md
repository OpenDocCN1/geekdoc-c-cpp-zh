In the example shown in Listing 15-4, we work in reverse to iterate across all of the cross-references *to* (as opposed to *from* in the preceding example) a particular symbol:

```
```
#include <idc.idc>
static list_callers(bad_func) {
    auto func, addr, xref, source;
❶   func = LocByName(bad_func);
    if (func == BADADDR) {
        Warning("Sorry, %s not found in database", bad_func);
    }
    else {
❷       for (addr = RfirstB(func); addr != BADADDR; addr = RnextB(func, addr)) {
❸           xref = XrefType();
❹           if (xref == fl_CN || xref == fl_CF) {
❺               source = GetFunctionName(addr);
❻               Message("%s is called from 0x%x in %s\n", bad_func, addr, source);
            }
        }
    }
}
static main() {
    list_callers("_strcpy");
    list_callers("_sprintf");
}
```
```

*Listing 15-4: Enumerating a function’s callers*

In this example, the LocByName ❶ function is used to find the address of a given (by name) bad function. If the function’s address is found, a loop ❷ is executed in order to process all cross-references to the bad function. For each cross-reference, if the cross-reference type ❸ is determined to be a call type ❹ cross-reference, the calling function’s name is determined ❺ and is displayed to the user ❻.

It is important to note that some modifications may be required to perform a proper lookup of the name of an imported function. In ELF executables in particular, which combine a procedure linkage table (PLT) with a global offset table (GOT) to handle the details of linking to shared libraries, the names that IDA assigns to imported functions may be less than clear. For example, a PLT entry may appear to be named _memcpy, when in fact it is named .memcpy and IDA has replaced the dot with an underscore because IDA considers dots invalid characters within names. Further complicating matters is the fact that IDA may actually create a symbol named memcpy that resides in a section that IDA names extern. When attempting to enumerate cross-references to memcpy, we are interested in the PLT version of the symbol because this is the version that is called from other functions in the program and thus the version to which all cross-references would refer.