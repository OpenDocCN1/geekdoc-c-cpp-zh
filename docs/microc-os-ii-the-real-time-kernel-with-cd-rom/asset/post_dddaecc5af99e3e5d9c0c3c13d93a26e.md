
## PC_GetDateTime()

```
void PC_GetDateTime(char *s)
```

PC_GetDateTime() is used to obtain the current date and time from the PC's real-time clock chip and return this information in an ASCII string that can hold at least 21 characters.

### Arguments

s is a pointer to the storage area where the ASCII string will be deposited. The format of the ASCII string is "YYYY-MM-DD HH:MM:SS" and requires 21 bytes of storage (note that there are two spaces between the date and the time).

### Returned Values

none

### Notes/Warnings

none

### Example

```
/* void Task (void *pdata)
{
   char s[80];
   .
   .
   for (;;) {
   .
   .
   PC_GetDateTime(&s[0]);
   PC_DispStr(0, 24, s, DISP_FGND_WHITE);
   .
   .
   }
}
```

## PC_GetKey()

```
BOOLEAN PC_GetKey(INT16S *key)
```

PC_GetKey() is used to see if a key has been pressed on the PC's keyboard, and if so, obtain the value of the key pressed. You normally invoke this function every so often (i.e., poll the keyboard) to see if a key has been pressed. Note that the PC actually obtains key presses through an ISR and buffers key presses. Up to 10 keys are buffered by the PC.

### Arguments

key is a pointer to where the key value will be stored. If no key has been pressed, the value contains 0x0000.

### Returned Values

TRUE is a key has been pressed, and FALSE otherwise.

### Notes/Warnings

none

### Example

```
void Task (void *pdata)
{
    INT16S  key;
    BOOLEAN avail;

    .
    .
    .
    for (;;) {
        .
        .
        .
        avail = PC_GetKey(&key);
        if (avail == TRUE) {
            /* Process key pressed */
        }
        .
        .
    }
}
```

## PC_SetTickRate()

```
void PC_SetTickRate(INT16U freq)
```

PC_SetTickRate() is used to change the PC's tick rate from the standard 18.20648Hz to something faster. A tick rate of 200Hz is a multiple of 18.20648Hz (the multiple is 11).

### Arguments

- freq is the desired frequency of the ticker.

### Returned Values

none

### Notes/Warnings

- 1. You can only make the ticker faster than 18.20648Hz.
- 2. The higher the frequency, the more overhead you impose on the CPU.

### Example

```
void Task (void *pdata)
{
    .
    .
    .
    OS_ENTER_CRITICAL();
    PC_VectSet(0x08, OSTickISR);
    PC_SetTickRate(400);      /* Reprogram PC's tick rate to 400 Hz */
    OS_EXIT_CRITICAL();
    .
    .
    .
    for (;;) {
        .
        .
        .
    }
}
```

## PC_VectGet()

```
void *PC_VectGet(INT8U vect)
```

PC_VectGet() is used to obtain the address of the interrupt handler specified by the interrupt-vector number. An 80x86 processor supports up to 256 interrupt/exception handlers.

### Arguments

vect is the interrupt-vector number, a number between 0 and 255.

### Returned Values

The address of the current interrupt/exception handler for the specified interrupt-vector number.

### Notes/Warnings

- 1. Vector number 0 corresponds to the reset handler.
- 2. It is assumed that the 80x86 code is compiled using the large model option and thus all pointers returned are far pointers.
- 3. It is assumed that the 80x86 is running in real mode.

### Example

```
void Task (void *pdata)
{
    void (*p_tick_isr)(void);

    .
    .
    .

    p_tick_isr = PC_VectGet(0x08);   /* Get tick handler address */

    .
    .
    .

    for (;;) {
        .
        .
    }
}
```

## PC_VectSet()

```
void PC_VectSet(INT8U vect, void (*pisr)(void))
```

PC_VectSet() is used to set the contents of an interrupt-vector-table location. An 80x86 processor supports up to 256 interrupt/exception handlers.

### Arguments

- vect is the interrupt-vector number, a number between 0 and 255.
- pisr is the address of the interrupt/exception handler.

### Returned Values

none

### Notes/Warnings

- 1. You should be careful when setting interrupt vectors. Some interrupt vectors are used by the operating system (DOS and/or µC/OS-II).
- 2. It is assumed that the 80x86 code is compiled using the large model option and thus all pointers returned are far pointers.

### Example

```
void InterruptHandler (void)
{
}

void Task (void *pdata)
{
    .
    .
    PC_VectSet(64, InterruptHandler);
    .
    .
    for (;;) {
        .
        .
    }
}
```

## 18.05 Bibliography

Chappell, Geoff
DOS Internals
Reading, Massachusetts
Addison-Wesley, 1994
ISBN 0-201-60835-9

Tischer, Michael
PC Internals, System Programming 5th Edition
Grand Rapids, Michigan
Abacus, 1995
ISBN 1-55755-282-7

Villani, Pat
FreeDOS Kernel
Lawrence, Kansas
CMP Books, 1996
ISBN 0-87930-436-7

## C Coding Conventions

Conventions should be established early in a project. These conventions are necessary to maintain consistency throughout the project. Adopting conventions increases productivity and simplifies project maintenance.

Many ways exist to code a program in C (or any other language). The style you use is just as good as any other, as long as you strive to attain the following goals:

- Portability
- Consistency
- Neatness
- Easy maintenance
- Easy understanding
- Simplicity

Whichever style you use, I emphasize that it should be adopted consistently throughout all your projects. I further suggest that a single style be adopted by all team members in a large project. To this end, I recommend that a C programming style document be formalized for your organization. Adopting a common coding style reduces code maintenance headaches and costs. Adopting a common style helps avoid code rewrites. This section describes the C programming style I use. The main emphasis on the programming style presented here is to make the source code easy to follow and maintain.

I don't like to limit the width of my C source code to 80 characters. My limitation is actually how many characters can be printed on an 8.5" by 11" page, using an 8-point, fixed-width font. With an 8-point font, you can accommodate up to 132 characters and have enough room on the left of the page for holes for insertion in a three-ring binder. Allowing 132 characters per line prevents having to interleave source code with comments.

### A.1 Header

The header of a C source file is shown below. Your company name and address can be on the first few lines, followed by a title describing the contents of the file. A copyright notice is included to give warning of the proprietary nature of the software.

```
/*
*****************************************************************************************
*
*               Company Name
*               Address
*
*
*   (c) Copyright 20xx, Company Name, City, State
*               All Rights Reserved
*
*
*
*   Filename      :
*   Programmer(s) :
*   Description   :
*****************************************************************************************
*/
/*$PAGE*/
```

The name of the file is supplied and is followed by the name of the programmer(s). The name of the programmer who created the file is given first. The last item in the header is a description of the contents of the file.

I like to dictate when page breaks occur in my listings if my code doesn't fit on a printed page. In fact, I like to find a logical spot such as after a comment block if both the comment block and the actual code don't fit on one page. For historical reasons, I insert the special comment /*$PAGE*/ followed by a form feed character (0x0C). I like to use the /*$PAGE*/ because it tells the reader where the page break occurs.

### A.2 Include Files

The header files needed for your project immediately follow the revision history section. You can either list only the header files required for the module or combine header files in a single header file as I do in a file called INCLUDES.H. I like to use an INCLUDES.H header file because it prevents you from having to remember which header file goes with which source file, especially when new modules are added. The only inconvenience is that it takes longer to compile each file.

```
/*
*****************************************************************************************
*                               INCLUDE FILES
*****************************************************************************************
*/
```
