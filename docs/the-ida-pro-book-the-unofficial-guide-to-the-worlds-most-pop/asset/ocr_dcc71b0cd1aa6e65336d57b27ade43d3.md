# # Basic IDA Navigation

In your initial experience with IDA, you may be happy to make use of nothing more than the navigational features that IDA has to offer. In addition to offering fairly standard search features that you are accustomed to from your use of text editors or word processors, IDA develops and displays a comprehensive list of cross-references that behave in a manner similar to hyperlinks on a web page. The end result is that, in most cases, navigating to locations of interest requires nothing more than a double-click.

# ## Double-Click Navigation

When a program is disassembled, every location in the program is assigned a virtual address. As a result, we can navigate anywhere within a program by providing the virtual address of the location we are interested in visiting. Unfortunately for us, maintaining a catalog of addresses in our head is not a trivial task. This fact motivated early programmers to assign symbolic names to program locations that they wished to reference, making things a whole lot easier on themselves. The assignment of symbolic names to program addresses was not unlike the assignment of mnemonic instruction names to program opcodes; programs became easier to read and write by making them easier to remember.

As we discussed previously, IDA generates symbolic names during the analysis phase by examining a binary's symbol table or by automatically generating a name based on how a location is referenced within the binary. In addition to its symbolic purpose, any name displayed in the disassembly window is a potential navigation target similar to a hyperlink on a web page. The two differences between these names and standard hyperlinks are (1) that the names are never highlighted in any way to indicate that they can be followed and (2) that IDA requires a double-click to follow rather than the single-click required by a hyperlink. We have already seen the use of names in various subwindows such as the Functions, Imports, and Exports windows. Recall that for each of these windows, double-clicking a name caused the disassembly view to jump to the referenced location. This is one example of the double-click navigation at work. In the following listing, each of the symbols labeled \textcircled{1} represents a named navigational target. Double-clicking any of them \textcircled{1} will cause IDA to relocate the display to the selected location.

```
```asm
.text:0040132B  loc_40132B      ; CODE XREF: 9sub_4012E4+8* j
.text:0040132B                    cmp     edx, 0CDh
.text:00401331                    jg      short 9loc_40134E
.text:00401333                    jz      9loc_40138F
.text:00401339                    sub     edx, 0Ah
.text:0040133C                    jz      short 9loc_4013A7
.text:0040133E                    sub     edx, 0CLh
.text:00401344                    jz      short 9loc_4013AF
.text:00401346                    dec     edx
.text:00401347                    jz      short 9loc_4013B7
.text:00401349                    jmp     9loc_4013DD ; default
.text:00401349                    ; jmp table 00401300 case 0
```
```