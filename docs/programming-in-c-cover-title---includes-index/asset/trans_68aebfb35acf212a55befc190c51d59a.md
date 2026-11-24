

| S.No | Symbol | Name | Description |
| :--- | :--- | :--- | :--- |
| 13. | Trapezoid | Manual operation | A process step that is not automated |
| 14. | Card shape | Card | Punch card I/O |
| 15. | Wavy rectangle | Punched tape | Punch tape I/O |
| 16. | Circle | On-page connector | Connector for joining two parts of a program. Should exist in a pair on a page |
| 17. | Pentagon | Off-page connector | Continuation onto another page |
| 18. | Circle with cross | Logical OR | Logical OR operation |
| 19. | Circle with X | Summing junction | Logical AND operation |
| 20. | Hourglass | Collate | Organizing data into a standard format or arrangement |
| 21. | Diamond with line | Sort | Sort data in some predefined order |
| 22. | Curved shape | Stored data | General data storage |
| 23. | Cylinder | Magnetic disk | Data storage on magnetic disk |
| 24. | Cylinder/Drum | Direct access storage | Storage on a hard drive |
| 25. | [Symbol: Internal storage] | Internal storage | Data stored in main memory (RAM) |
| 26. | [Symbol: Magnetic tape] | Magnetic tape | Data storage on magnetic tape |
| 27. | [Symbol: Flow lines arrow] | Flow lines | Indicates the direction of flow of information |
| 28. | [Symbol: Annotation bracket] | Annotation | Used for comment writing |

Creating flowcharts is more of an art than a science. There is no unique correct flowchart for solving a given problem. Each programmer can come up with his or her own flowchart, provided the formal rules for drawing flowcharts are observed. Though there are no hard and fast rules, the guidelines for drawing flowcharts are as follows:

- 1. Every flowchart should begin with a terminator labeled ‘Start’ and end with a terminator labeled ‘Stop’. These merely indicate the physical starting and terminating points of the flowchart.
- 2. Symbols in the flowchart are connected by lines with arrowheads to define the direction of flow from step to step. The default direction of flow is from top to bottom of the page and from left to right. Arrowheads should be used to show the direction of the flow, especially if it is other than top to bottom or left to right.
- 3. Lines should never cross. In certain circumstances, a programmer may find it difficult to avoid crossing a line or to prevent drawing a long and jagged line between the symbols. In such circumstances, the connector symbols can be used to keep the flowchart simple. The connector symbol indicates a transfer of flow and thus, always appears in pairs. An arrowhead leading into the connector indicates that the control is to be transferred to the point at which that connector's counterpart appears. An arrowhead leading from a connector indicates the point at which the control re-enters the flowchart.
- 4. Only one flow line should come out from a process symbol.
- 5. Only one flow line should enter a decision symbol, but two or three should come out of it. Labels should be placed on flow lines coming out of the decision symbol to indicate the decision.
- 6. Write within symbols briefly. Additional necessary information to describe data or computational steps can be provided by using the annotation symbol.
- 7. The symbols may be drawn of any size, only the shape is standard.

Figure B.1 illustrates a flowchart to add n numbers.

![](img/3d14756609e8eafda95ec23c7624d706_706_0.png)

Figure B.1 | Flowchart to add n numbers

## Appendix C

### TRANSLATION LIMITS

According to ANSI/ISO standard, each compiler conforming to the standard should be able to translate and execute a program that contains constructs subject to the following limits:

- - 127 nesting levels of blocks
- - 63 nesting levels of conditional inclusion
- - 12 pointer, array and function declarators (in any combinations) modifying an arithmetic, structure, union or incomplete type in a declaration
- - 63 nesting levels of parenthesized expressions within a full expression
- - 63 significant characters in an internal identifier (i.e. with internal linkage) or a macro name
- - 31 significant characters in an external identifier (i.e. external linkage)
- - 4095 external identifiers in one translation unit (i.e. file)
- - 511 identifiers with block scope declared in one block
- - 4095 macro identifiers simultaneously defined in one preprocessing translation unit
- - 127 parameters in one function definition
- - 127 arguments in one function call
- - 127 parameters in one macro definition
- - 127 arguments in one macro invocation
- * 4095 characters in a logical source line
- * 4095 characters in a character string literal
- * 15 nested levels for #included files
- * 1023 case labels for a switch statement (excluding those for any nested switch statements)
- * 1023 members in a single structure or union
- * 1023 enumeration constants in a single enumeration
- * 63 levels of nested structure or union definition in a single structure definition-list

## Appendix D

### ROM-BIOS AND DOS SERVICES

Table D.1 presents an elaborate interrupt list along with the values to be placed in the input registers before calling the interrupts and the values returned by them. The exhaustive input interrupt list may run up to thousands of pages and listing it is beyond the scope of this book.

### Table D.1 | Interrupt list

| S.No | int No. | Purpose | Service | Inputs | Returns | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1. | 0x05 | Print screen | - | - | Nothing | Sends screen contents to printer. Works in text mode |
| 2. | 0x10 | Video | | | | |
| i. | | Set video mode | 0 | AH=0x00 AL=Desired Video mode | Nothing | The value of AL and corresponding video modes are: 0x0: 40x25 text, 16 grey 0x1: 40x25 text, 16 grey 0x2: 80x25 text, 16/8 color 0x3: 80x25 text, 16/8 color 0x4: 320x200 graphics, 4 color 0x5: 320x200 graphics, 4 grey 0x6: 640x200 graphics, mono 0x7: 80x25 text, mono 0x8: 160x200 graphics, 16 color 0x9: 320x200 graphics, 16 color 0xA: 640x200 graphics, 4 color 0xD: 320x200, 16 color EGA, VGA 0xE: 640x200, 16 color EGA, VGA 0xF: 640x350, mono EGA, VGA 0x10: 640x350, 4 or 16 color EGA, VGA 0x11: 640x480 graphics, 2 color or 0x12: 640x480 graphics, 16 color, or VGA 0x13: 320x200 graphics, 256 color, VGA |
| ii. | | Set cursor size-text mode | 1 | AH=0x01 CH=cursor start scan line and options CL=bottom scan line containing cursor | Nothing | Bits of the CH register and corresponding register options: Bit(s) Description 7 5 cursor blink (00=normal, 01=invisible, 10=erratic, 11=slow) 09(normal, other=invisible on EGA/VGA) 4-0 topmost scan line containing cursor |
| iii. | | Set cursor position | 2 | AH=0x02 BH=page number DH=row (00 is top) DL=column (00 is left) | Nothing | |
| iv. | | Get cursor position | 3 | AH=0x03 BH=page number | CH=start scan line CL=end scan line DH=row DL=column | |
| v. | | Select active display page | 5 | AH=0x05 AL=new page number | Nothing | Specify which of the multiple display pages will be visible |
| vi. | | Scroll window up | 6 | AH=0x06 AL=number of lines by which to scroll up BH=attribute used to write blank lines at the bottom of the window CH, CL=row, column of window's upper left corner DH, DL=row, column of window's lower right corner | Nothing | Affects only the current active page |
| vii. | | Scroll window down | 7 | AH=0x07 AL=number of lines by which to scroll down BH=attribute used to write blank lines at the top of the window CH, CL=row, column of window's upper left corner DH, DL=row, column of window's lower right corner | Nothing | Affects only the current active page |
| viii. | | Set color palette | B | AH=0x0B BH=palette color ID BL=color to be used with the palette | Nothing | Works for CGA/EGA/VGA only |
| ix. | | Display pixel | C | AH=0x0C AL=pixel value CX=pixel column DX=pixel row BH=page number | Nothing | |
| x. | | Read pixel | D | AH=0x0D CX=pixel column DX=pixel row BH=page number | AL=pixel value | |
| xi. | | Get current video mode | F | AH=0x0F | AH=number of character columns on screen AL=display mode BH=active page number | |
| 3. | 0x11 | Get equipment list | - | Nothing | AX-equipment list | Bits of AX represents: Bit(s) Description 0 disk drive present/absent (0 absent, 1 present) 1 math coprocessor present/absent (0 absent, 1 present) 2-3 RAM in 16kb blocks initial video mode 00= unused 01=40x25 color 10=80x25 color 11=80x25 mono Number of disk drives DMA present/absent (0 absent, 1 present) Number of serial ports Game port (0 absent, 1 present) serial printer number of printers |

