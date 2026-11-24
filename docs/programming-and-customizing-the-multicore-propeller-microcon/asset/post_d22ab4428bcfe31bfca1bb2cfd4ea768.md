
- Copy the test code and any objects it relies on into the same directory with the PASD software and PASDebug object.
- Verify that the object's system clock settings are at least 5 MHz with an external crystal. (The next example and the one included with PASD uses the same 80-MHz system clock settings from the Parallax Serial Terminal and ViewPort examples.)
- Comment any other code that might try to access the programming port (ViewPort, Parallax Serial Terminal, etc.).
- Add a declaration for the PASDebug object.

```
' {
OBJ
  dbg   :   "PASDebug"    '<---- Add for Debugger
' }
```

After the cognew command that launches the assembly routine into a cog, add a call to the PASDebug object's Start method that passes the address where the assembly code starts. (31 and 30 are the Propeller I/O pins used for COM port communication through the Propeller programming tool.)

```
cognew(@entry, @a)
' {
  dbg.start(31, 30,@entry)   'debugger
' }
```

At address 0 in the code, just after org and the entry point label, add the PAS Debugger Kernel.

```
DAT
      org
.
.
Entry
entry
' {
==== Debugger Kernel add this at Entry (Addr 0) ====
long $34FC1202,$6CE81201,$83C1200B,$8BCDE00A,$87BCE003,$8BCE0DA
long $EC7CE0E5,$a0BC1207,$5C7C0003,$5C7C0003,$7FFC,$7FF8
.
' }
```

Note that each of these PASD additions starts with '{' and ends with '}'. Since, at the time of this writing, the Propeller Tool software does not perform conditional compilations, this saves time adding and removing the assembly debugging functionality. The leftmost apostrophes can be removed to comment out the debugging code, or added back to uncomment them. For example, this code is not commented:

```
' {
dbg.start(31, 30, @entry) ' debugger
' }
```

Now, it's commented:

```
' {
' dbg.start(31, 30, @entry) ' debugger
' }
```

Also, an apostrophe following each brace makes it possible to use a couple of find or replace sessions to quickly uncomment and comment the debugger code.

Timestamp Dev (ASM).spin is a test program for an assembly routine that performs the same function as the TimerMs method in Timestamp Object.spin. In fact, the required changes to substitute the assembly routine for the TimerMs method in the Timestamp Object would be minimal. The cognew command would have to be modified to launch the assembly code, and the stack variable array could be removed since assembly language does not require stack space in Main RAM that cogs executing Spin code use for expression calculations, method parameters, return addresses, and return values.

```
" Timestamp Dev (ASM).spin
" Supplies minutes, seconds, milliseconds timestamp upon request.

CON ' Constant declarations
_clkmode = xtal + pll16x ' System clock settings
_xinfreq = 5_000_000

VAR ' Variable declarations
long cog, m, s, ms, dt, semID ' Counting variables

OBJ ' Object declarations
' {
dbg : "PASDebug" '<--- Add for Debugger
' }

PUB TestStart ' TestStart method
m := 10 ' Initialize Spin Vars
s := 59
ms := 999
dt := clkfreq/1000

if not semID := locknew
    cognew(@entry, @m)
'({
    dbg.start(31,30,@entry)
}')
Repeat

' Check out a lock
'<--- Add for Debugger
' Keep cog running

DAT
    org
'
' Entry
entry
'({
    ------ Debugger Kernel add this at Entry (Addr 0) ------
    long $34FC1202,$6EC81201,$83C120B,$8BC0E0A,$6E7C0E03,$8BC0E0A
    long $EC7C0E05,$80BC1207,$5C7C0003,$5C7C0003,$7FFC,$7FF8
}')

    mov     addr, par       ' Copy par -> addr
    rdlong  m, addr         ' Copy m -> m
    add     addr, #4        ' Point at next long
    rdlong  s, addr         ' s -> s
    add     addr, #4        ' Point at next long
    rdlong  ms, addr        ' ms -> ms
    add     addr, #4        ' Point at next long
    rdlong  dt, addr        ' dt -> dt
    add     addr, #4        ' Point at next long
    rdlong  sID, addr       ' semID -> sID
    mov     t, cnt          ' Copy cnt -> t
    add     t, _dt          ' Add _dt to t
timekeeper  waitcnt t, dt     ' Wait for t=dt
    add     ms, #1          ' ms++
    cmp     ms, k       wz  ' if ms==1000
    if_z  mov     ms, #0          ' ms:=0
    if_z  add     s, #1           ' s++
    if_z  mov     s, #60      wz  ' if s==60
    if_z  mov     s, #0           ' s:=0
    if_z  add     m, #1           ' m++
    if_z  cmp     m, #60      wz  ' if m==60
    if_z  mov     m, #0           ' m:=0
:loop   if_z  lockset sID       wz  ' if not lockset sID
    if_nz jmp     #:loop
    mov     addr, par       ' Copy par -> addr
    wrlong  m, addr         ' Copy m -> m
    add     addr, #4        ' Point at next long
    wrlong  s, addr         ' Copy s -> s
    add addr, #4 ' Point at next long
    wrlong _ms, addr ' Copy _ms -> ms
    lockret sid ' Clear lock bit
    jmp #timekeeper ' Goto timekeeper

. Initialized data ' Cog RAM ASM vars
k long 1000 ' k := 1000

. Uninitialized data
_m res 1 ' More ASM variables
_s res 1
_ms res 1
_dt res 1
sid res 1
t res 1
addr res 1
```

The code between the Debugger Kernel and the timekeeper labels is responsible for copying initial values from Main RAM to Cog RAM. One important first test to run on assembly code is to make sure these values have been copied correctly. To run this test with PASD:

- Download PASD from www.insinox.ch/propeller/prop_pasd.html.
- Read the documentation and try the example code included in the download.
- Make sure that Timestamp Dev (ASM).spin is in the same folder with PASDebug.spin.
- Open Timestamp Dev (ASM) with the Propeller Tool software.
- If you don't know which COM port the Propeller chip is connected to for programming, press F7 in the Propeller Tool software and make a note of it.
- Run PASD.
- In PASD, click the COM menu and set the COM port to the Propeller chip's programming port.
- In PASD, click File and select Upload Code F11.

## F11 VERSUS F2 IN PASD

File → Upload Code F11 in PASD loads the code into the Propeller chip and copies the ASM code to PASD. In contrast, Get ASM Code F2 just copies the ASM code over. It can be used if you manually uploaded the code with the Propeller Tool using either F10 or F11. You can then just use F2 in PASD to make a copy of the ASM code since it has already been loaded into the Propeller Chip. Each time you make a change to the ASM code with the Propeller Tool, make sure to load the modified code into the Propeller chip and get the latest copy into PASD, either with F11 from PASD or a combination of F10 or F11 in the Propeller Tool and F2 in PASD.

PASD then finds the Propeller Tool software, loads its code into the Propeller, makes a copy of the assembly language code, and loads it into PASD. When PASD reappears in the foreground, the address to the left of the first assembly instruction at Addr 00C near the upper-left corner of Fig. 3-24 should be highlighted.

- Use the Debug menu to open the Main RAM, Cog RAM, and Pin viewers.
- In the Main RAM viewer, select $L dec to display the long value stored at each address as hexadecimal and then as decimal.
- In the Cog RAM Viewer, scroll to Addr 020C. It should show the label k. You may also need to make the Value column wider to see the decimal equivalent to the right of its hexadecimal value.
- In the PASD window, select the check box to the left of the timekeeper label (Addr 018) to set a breakpoint there.
- Click the Debug menu and select Run F5.

The highlighting should advance from Addr 00C to Addr 018, indicating that the code ran until it stopped at the breakpoint.

- Arrange the windows as shown in Fig. 3-24.

![](img/f49ac5502ff0e4268887508723e34748_133_0.png)

Figure 3-24 PASD assembly debugging session.

The assembly code between the Debugger Kernel and timekeeper label copies the contents of the m, s, and ms Spin variables in Main RAM to Cog RAM registers named _m, _s, and _ms. PASD lets you examine both the Propeller chip's Main RAM and Cog RAM to make sure the values were copied correctly. The command cognew(@entry, @m) launches the assembly code starting at the entry label into a new cog, and the address of the Spin variable m is passed to the cog's parameter register. The assembly language keyword for this register is par. The Main RAM viewer automatically starts displaying Main RAM from the par address. Notice that the initial values of 10, 59, and 999 are the first three values in the viewer. These correspond to the values that were loaded into the Timestamp Dev (ASM) object's global m, s, and ms Spin variables. Down in the Cog RAM viewer, the second line from the top shows that _m stores the value 10, and the third and fourth lines from the top show that _s and _ms store 59 and 999, respectively. So the assembly code passed the initialization test.

The PASD software's Debug menu also has Run, Stop, Step, Step over, and Set address for navigating your code while debugging. This software is a truly an invaluable tool for debugging Propeller assembly language code. For the price of a small download, this software can help save significant amounts of development time.

## Summary

This chapter focused on debugging code for multiple cogs. The best form of debugging is bug prevention. Parallax addressed bug prevention well in the Propeller chip's design by providing features in the chip's architecture and programming languages that prevent many multiprocessing bugs. Utilizing objects to manage code that runs in other cogs is also an important way to prevent bugs. Prewritten objects that perform many common tasks are available from http://obex.parallax.com and advice on how to incorporate them into applications is also readily available from the Propeller forum at http://forums.parallax.com. Building block objects with code that runs in more than one cog follow a set of conventions for including Start and Stop methods to launch and shut down code that runs in another cog, along with any methods needed for configuration or information exchange between cogs.

One of the most common root causes of multiprocessing bugs is our natural tendency to forget that different segments of code are executing by different processors. Other common bugs relate to I/O and timing. For I/O, the most common bug is forgetting to add I/O assignments at the start of a method that gets launched into a new cog. If a cog is working with certain I/O pins, the method that gets launched into a new cog should initialize the I/O pin settings. Three common coding errors related to timing include forgetting to declare the clock settings, using waitcnt(delay) instead of synchronized delays with t:=cnt... waitcnt (t+=delay), and writing code in a loop that takes longer than the synchronized waitcnt delay.

Although contention over an individual memory element is impossible with the Propeller chip, thanks to the fact that its Hub gives each cog main memory access in a round-robin fashion, two different processors accessing a group of longs during the
