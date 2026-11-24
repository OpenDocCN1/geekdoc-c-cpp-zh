
| S.No | int No. | Purpose | Service | Inputs | Returns | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| xxvi. | 4E | Find first matching file | | AL=0x4E DS:DX=segment: offset address of file name. File name can contain wild card characters. CX= file attributes used while searching | If unsuccessful: Carry flag-set AX=error code If successful: carry flag-clear Disk transfer area is setup with the file information. The file information is 43 bytes long and contains following details: 0-20 reserved bytes 21 file attributes 22-23 time of creation/ modification 24-25 date of creation/ modification 26-30 file size 31-42 file name If function unsuccessful: Carry flag-set AX=error code | File attributes are bit encoded. The bits of CX register signifies: Bit 0=1 Read only Bit 1=1 Hidden Bit 2=1 System Bit 3=1 Volume label entry Bit 4=1 Sub-directory entry Bit 5=1 Archive bit Bit 6=1 Unused Bit 7=1 Unused |
| xxvii. | 4F | Find next matching file | | AH=0x4F Assumes that DTA points to buffer used by previous successful interrupt 0x21, function 0x4E | If successful: Carry flag-clear Disk transfer area is set up with the file information. The file information is 43 bytes long and contains detail given in service 0x4E If unsuccessful: Carry flag-set AX=error code | This service is useful for write own DIR command |
| xxviii. | 56 | Rename file | | AH=0x56 DS:DX=segment: offset address of file to be renamed. Wild card characters are not allowed. ES:DI: segment: offset address of new name of file. Wild card characters are not allowed. | If successful: carry flag-clear If unsuccessful: Carry flag-set AX=error code | Supports full pathnames and allows renaming files across directories. In DOS version 3.0 and later, this function can be used to rename directories. |
| 11. | 0x33 | Mouse | | | | |
| i. | | Reset mouse and get status | 0 | AX=0x00 | AX=0xFFFF if mouse support is available AX=0 if mouse support is not available BX-number of buttons | Resets mouse to default driver values. Mouse is positioned to screen centre. Mouse cursor is reset and hidden |
| ii. | | Show mouse cursor | 1 | AX=0x01 | Nothing | |
| iii. | | Hide mouse pointer | 2 | AX=0x02 | Nothing | |
| iv. | | Get mouse position and button status | 3 | AX=0x03 | CX-horizontal x position (0-639) DX-vertical y position (0-199) BX-Button status | The bits of BX signifies: Bit(s) Description 0 Left button pressed 1 Right button pressed 2 Center button pressed |
| v. | | Set mouse cursor position | 4 | AX=0x04 CX-horizontal position DX-vertical position | Nothing | Default cursor position is at the screen center. The position must be within the range of the current video mode. The position may be rounded to fit screen mode resolution |
| vi. | | Set mouse horizontal Min/Max position | 7 | AX=0x07 CX-maximum horizontal position DX-maximum horizontal position | Nothing | Restricts mouse horizontal movement to window. If minimum value is greater than the maximum value, the values are swapped |
| vii. | | Set mouse vertical Min/Max position | 8 | AX=0x08 CX-maximum vertical position DX-maximum vertical position | Nothing | Restricts mouse vertical movement to window. If minimum value is greater than the maximum value, the values are swapped |

## Appendix E

### GRAPHICS PROGRAMMING

### E.1 Computer Graphics

These days, computers have invaded the field of art. They have been used in many graphical applications such as interior designing, architectural planning, flight simulation, virtual museums, pencil drawings, caricature generation, video games, animations, etc. The journey of computer graphics formally began in 1963, when Ivan Sutherland, the father of Computer Graphics, demonstrated the use of computers for the interactive design of line drawings. Sutherland developed a system, called Sketchpad, for man–machine interactive picture generation that made people aware of the potential capabilities of the computers that can be used in the field of graphics. His work gave a boost to the developments in the field of computer graphics, and by the end of 1970, a large number of algorithms existed for scan conversion, hidden line/surface removal, shading and rendering. These developments were sufficient for computer graphics to be adopted as an efficient, powerful and economical tool for engineers, scientists, designers, illustrators and artists.

This appendix provides a basic introduction about graphics programming using Turbo C 3.0. However, if you are passionate about graphics programming and want to develop some real-time graphical applications, I suggest you learn and use Open Graphics Library (OpenGL). OpenGL consists of over 250 standard library functions that can be used to draw two-dimensional and three-dimensional scenes, which are as realistic as photographs.

### E.2 Initializing Graphics Mode in Turbo C 3.0

The first step in graphics programming is to initialize the graphics mode. In Turbo C 3.0, the graphics mode can be initialized by calling the function initgraph. The prototype of the function initgraph is void initgraph(int *graphdriver, int *graphmode, char *pathtodriver); and is available in the header file graphics.h. The important points about the use of the function initgraph are as follows:

- 1. The function initgraph accepts three arguments: the graphics driver, the graphics mode and the path to the driver.
- 2. The argument “graphdriver” is an integer that specifies the graphics driver to be used. The graphics driver constants enumerated in the header file graphics.h are listed in Table E.1.

### Table E.1: Graphics driver constants and their values

| Graphics driver constant | Value |
| :--- | :--- |
| DETECT | 0 |
| CGA | 1 |
| MCGA | 2 |
| EGA | 3 |
| EGA64 | 4 |
| EGAMONO | 5 |
| IBM8514 | 6 |
| HERCMONO | 7 |
| ATT400 | 8 |
| VGA | 9 |
| PC3270 | 10 |

The graphics driver can be detected automatically by using the macro DETECT. The macro DETECT, defined in the header file graphics.h, requests the function initgraph to automatically determine which graphics driver to load in order to switch to the highest resolution graphics mode.

- 3. The argument “graphmode” is an integer that specifies the graphics mode. If the macro DETECT has been used to determine the graphics driver, the function initgraph sets "graphmode" to the highest resolution available for the detected driver.
- 4. The argument pathdriver is a string that specifies the directory path where the function initgraph initially looks for the graphics driver (.BGI files). BGI stands for Borland Graphics Interface. If the drivers are not present in the listed directory, the drivers are searched in the current working directory. If the BGI files are present in the current working directory, an empty string, i.e. “” can be given as an argument for this parameter.
- 5. The function initgraph loads the graphics driver from the disk and initializes the graphics mode. Once the graphics mode is initialized, the coordinate system (with the resolution depending upon the given graphics mode) is established and the screen is cleared. The origin of the established coordinate system is at the top left corner. The x-coordinates increase towards the right and the y-coordinates increase in the downward direction.
- 6. The initgraph function also resets all graphics settings (color, palette, current position, viewport, etc.) to their defaults. Whether the function initgraph has successfully initialized the graphics mode or not can be determined by checking the value returned by the function graphresult. The function graphresult returns 0 if the graphics mode is successfully initialized, otherwise it returns a negative value ranging from -1 to -18 to indicate a graphics error. Various graphics error constants along with their values have been enumerated in the header file graphics.h.
- 7. Another way to check whether the graphics mode has been successfully initialized or not is by looking at the screen. When the graphics mode is successfully initialized, there will be no cursor blinking on the screen as it blinks in the text mode. This is one of the major differences between the text mode and the graphics mode.

### E.3 Drawing Basic Shapes

After the graphics mode has been successfully initialized, the basic shapes can be drawn by using the standard library functions like line, circle, rectangle, ellipse, sector, drawpoly, etc. The complex two-dimensional and three-dimensional scenes can also be created by making use of these primitive functions in an intelligent manner. This section describes how to draw basic shapes using these primitive functions.

### E.3.1 Simple Line Drawing

The functions line, linerel and lineto can be used to draw the lines according to the current color, line style and thickness settings. The prototypes of these functions are available in the header file graphics.h. The important points about the line-drawing functions available in the graphics library are as follows:

- 1. The prototype of the function line is void line(int x1, int y1, int x2, int y2). It draws a line from the coordinate (x1,y1) to the coordinate (x2,y2) using the current color, line style and thickness. It does not update the value of the current position (CP).
- 2. The prototype of the function linerel is void linerel(int dx, int dy). It draws a line from the coordinate position described by CP to the coordinate that is relative distance (dx,dy) apart from CP. The value of CP is advanced by (dx,dy).
- 3. The prototype of the function lineto is void lineto(int x, int y). It draws a line from the coordinate position described by CP to the coordinate (x,y). The value of CP becomes (x,y).

Program E.1 illustrates the use of the line-drawing functions to draw a triangle.

| Line | Prog E.1-c | Output window |
| :--- | :--- | :--- |
| 1 | //Line drawing functions | Remarks: |
| 2 | #include<stdio.h> | • The third argument to the initgraph function is the path of the directory where .BGI files are present. The path of the directory containing .BGI files may be different on your system |
| 3 | #include<conio.h> | • The initgraph function resets all the graphics settings |
| 4 | #include<graphics.h> | • The value of CP is set to (0,0) and the color is set to white |
| 5 | main() | • The function moveto in line number 22 sets the value of CP |
| 6 | { | • The prototype of the function moveto is void moveto(int x, int y). It moves the current position to (x,y) |
| 7 | //request auto detection | |
| 8 | int gdriver=DETECT, gmode; | |
| 9 | //initialize the graphics mode | |
| 10 | initgraph(&gdriver, &gmode, "d:\\tc\\bgi"); | |
| 11 | //read the result of initialization | |
| 12 | errcode=graphresult(); | |
| 13 | //terminate if graphics mode is not properly initialized | |
| 14 | if(errcode!=0) | |
| 15 | { | |
