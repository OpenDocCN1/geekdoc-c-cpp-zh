Throughout the course of the book we will show additional algorithms that IDA applies in choosing names for program data locations.

# ### The Segments Window

The Segments window displays a summary listing of the segments present in the binary file. Note that what IDA terms *segments* are most often called *sections* when discussing the structure of binary files. Do not confuse the use of the term *segments* in this manner with the memory segments associated with CPUs that implement a segmented memory architecture. Information presented in the window includes the segment name, start and end addresses, and permission flags. The start and end addresses represent the virtual address range to which the program sections will be mapped at runtime. The following listing is an example of Segments window content from a Windows binary.

| Name | Start | End | R | W | X | D | L | Align | Base | Type | Class | AD | es | ss | ds | fs | gs |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| UPX0 | 00401000 | 00407000 | R | W | X | . | L | para | 0001 | public | CODE | 32 | 0000 | 0000 | 0001 | FFFFFFFF | FFFFFFFF |
| UPX1 | 00407000 | 00408000 | R | W | X | . | L | para | 0002 | public | CODE | 32 | 0000 | 0000 | 0001 | FFFFFFFF | FFFFFFFF |
| UPX2 | 00408000 | 0040803C | R | W | . | . | L | para | 0003 | public | DATA | 32 | 0000 | 0000 | 0001 | FFFFFFFF | FFFFFFFF |
| .idata | 0040803C | 00408050 | R | W | . | . | L | para | 0003 | public | XTRN | 32 | 0000 | 0000 | 0001 | FFFFFFFF | FFFFFFFF |
| UPX2 | 00408050 | 00409000 | R | W | . | . | L | para | 0003 | public | DATA | 32 | 0000 | 0000 | 0001 | FFFFFFFF | FFFFFFFF |

In this case, we might quickly suspect that something is funny with this particular binary since it uses nonstandard segment names and has two executable segments that are writable, thus indicating the possibility of self-modifying code (more on this in Chapter 21). The fact that IDA knows the size of a segment does not indicate that IDA knows the contents of the segment. For a variety of reasons, segments often occupy less space on disk than they do in memory. In such cases, IDA displays values for the portions of the segment that IDA has determined it could fill from the disk file. For the remainder of the segment, IDA displays question marks.

Double-clicking any entry in the window jumps the disassembly view to the start of the selected segment. Right-clicking an entry provides a context menu from which you can add new segments, delete existing segments, or edit the properties of existing segments. These features are particularly useful when reverse engineering files with nonstandard formats, as the binary's segment structure may not have been detected by the IDA loader.

Command-line counterparts to the Segments window include objdump (-h), readelf (-S), and dumpbin (/HEADERS).

# ### The Signatures Window

IDA makes use of an extensive library of signatures for identifying known blocks of code. Signatures are used to identify common compiler-generated startup sequences in an attempt to determine the compiler that may have been used to build a given binary. Signatures are also used to categorize functions as known library functions inserted by a compiler or as functions added to the binary as a result of static linking. When IDA identifies library