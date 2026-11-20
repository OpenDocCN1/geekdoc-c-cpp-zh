
## Printer Management

The C++ programming language allows us to manage and performs different operations on the printer device using computer programming. The following two methods are used to manage the printer device using programming:

- Printer Management using BIOS Functions
- Printer Management using Library Functions

### Printer Management using BIOS Functions

The interrupt number 17h or 0x17 is used to manage the printer device and perform different operations on it. This interrupt is used to invoke the printer services in BIOS. The interrupt 17h or 0x17 provides three services. Following are the details of these services:

| Service # | Descriptions and Input Values | Output |
|---|---|---|
| 00 | This service is used to print a character. Input Values: AH = 0x00 AL = ASCII code of character DX = Port interface number (LPT number). 0 = LPT1, 1 = LPT2, 2 = LPT3, 3 = LPT4 | AH = Status |
| 01 | This service is used to initialize the printer port. Input Values: AH = 0x01 DX = Port interface number (0 to 3). | AH = Status |
| 02 | This service is used to read the printer status. Input Values: AH = 0x02 DX = Port interface number (0 to 3). | AH = It returns six output values such as the printer time out, I/O error, printer selected, printer out of papers, acknowledgment, and printer not busy. |

### Printer Management using Library Functions

The C++ programming language provides two library functions that are used to manage the printer device and perform different operations on it. These functions are declared in the header file BIOS.H. Following are the details of these functions:

- The biosprint() Function
- The _bios_printer() Function

These functions use the BIOS interrupt 17h and perform various operations on the printer identified by the port. Following are the general declarations of these functions:

```
int biosprint(int cmd, int abyte, int port);
unsigned _bios_printer(int cmd, int port, int abyte);
```

The above both the functions have three arguments. The first argument cmd specifies the printer function to be performed. There are three printer functions declared in the header file BIOS.H. Following are the details of these functions:

| Value | Function | Description |
|---|---|---|
| 0 | PRINTER_WRITE | It prints the character in byte |
| 1 | PRINTER_INIT | It initializes the printer port |
| 2 | _PRINTER_STATUS | It reads the printer status |

The cmd argument of the biosprint( ) function uses the numeric values from 0 to 2 while the cmd argument of the _bios_printer( ) function uses the constant values. The second argument abyte specifies the character to be printed. Its value is from 0 to 255. The third argument port specifies the printer port such as 0 = LPT1, 1 = LPT2, 2 = LPT3, 3 = LPT4.

### Return Value:

The biosprint() and _bios_printer() functions return the printer port status encoded into the low-order byte of the return value. Following are the details of the return value:

| Bit | Service # | Description |
|---|---|---|
| 0 | 0x01 | It checks the printer time out. The BIOS tries to accomplish a process. If the process does not complete in a specified time then BIOS generates the time out error. |
| 3 | 0x08 | The printer I/O error. |
| 4 | 0x10 | It checks either the printer is online or offline. If its bit is 1 then the printer is online and if its bit is 0 then the printer is offline. |
| 5 | 0x20 | It checks either the printer is out of papers or not. |
| 6 | 0x40 | It is Acknowledge that checks either the last byte has successfully received or not. If its bit is 1 then it indicates that the last byte has successfully received and if its bit is 0 then it indicates that the last byte has not successfully received. |
| 7 | 0x80 | It checks either the printer is busy or not. If its bit is 0 then the printer is busy and if its bit is 1 then the printer is not busy. |

### Program # 26

Write a program that checks the printer either it is out of papers or not.

### Program

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
union REGS in, out;
in.h.ah = 1;    //initialize the printer
in.x.dx = 0;            //printer port i.e. LPT1
int86(0x17, &in, &out);
in.h.ah = 2;            //check the printer status
in.x.dx = 0;            //printer port i.e. LPT1
int86(0x17, &in, &out);
//Check the printer either it is out of papers or not
if((out.h.ah & 0x20) != 0x20)
    cout<<"The printer is out of papers";
else
    cout<<"The printer is not out of papers";
getch();
}
```

### Program # 27

Write a program that checks the printer either it is busy or not.

### Program

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
    union REGS in, out;
    in.h.ah = 1;            //initialize the printer
    in.x.dx = 0;            //printer port LPT1
    int86(0x17, &in, &out);
    in.h.ah = 2;            //check the printer status
    in.x.dx = 0;            //printer port LPT1
    int86(0x17, &in, &out);
    //Check the printer either it is busy or not
    if((out.h.ah & 0x80) != 0x80)
        cout<<"The printer is busy";
    else
        cout<<"The printer is not busy";
    getch();
}
```

### Program # 28

Write a program that prints a character on the paper.

### Program

```
#include<iostream.h>
#include<conio.h>
#include<dos.h>
void main()
{
union REGS in, out;
in.h.ah = 1; //initialize the printer
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
in.h.ah = 2; //check the printer status
in.x.dx = 0; //printer port LPT1
int86(0x17, &in, &out);
if(((out.h.ah & 0x20) != 0x20) || ((out.h.ah & 0x80) != 0x80))
cout<<"The printer is busy or out of papers";
else
{
cout<<"The printing is progress";
in.h.ah = 0; //print a character
in.h.al = '*'; //print an asterisk
int86(0x17, &in, &out);
}
getch();
}
```

## Keyboard Management

The keyboard can be handled using the following two methods:

- Keyboard Management using BIOS Functions
- Keyboard Management using Library Functions

### Keyboard Management using BIOS Functions

The interrupt 16h (0x16) is used to manage the keyboard. It invokes the standard keyboard services in BIOS. This interrupt provides three services for different operations. Following is the details of these services:

| Service No | Descriptions and Input Values | Output |
| :--- | :--- | :--- |
| 0x00 | This service waits until a next key is pressed at the keyboard. **Input Value:** AH = 0x00 | |
| 0x01 | This service is used to check the keyboard keys availability. When any key is pressed from the keyboard then it returns true. **Input Value:** AH = 0x01 | If no key is pressed from the keyboard then it returns 0 to the low-order byte register AL i.e. AL = 0. |
| 0x02 | This service is used to return the current shift key status either it is available or not. The shift keys are Right Shift key, Left Shift key, Ctrl key, Alt key, Scroll Lock key, Num Lock key, Caps Lock key and Insert key. | When any shift key is ON then this service returns the hexadecimal value for that key to the Low-order byte register AL. For example: When the Right Shift key is ON then it returns AL = 0x01 When the Left Shift key is ON then it returns AL = 0x02 When the Ctrl key is ON then it returns AL = 0x04 When the Alt key is ON then it returns AL = 0x08 When the Scroll Lock key is ON then it returns AL = 0x10 When the Num Lock key is ON then it returns AL = 0x20 When the Caps Lock key is ON then it returns AL = 0x40 When the Insert key is ON then it returns AL = 0x80 |

### Program # 29

Using the BIOS functions write a program that displays a message on the screen continuously until we press any key from the keyboard.

### Program

```
#include<iostream.h>
#include<dos.h>
void main()
{
union REGS inreg, outreg;
inreg.h.ah = 0x01;
int86(0x16, &inreg, &outreg); //execute interrupt 16h
//Check the keys status if no key is pressed then continue
while(outreg.h.al == 0)
{
cout<<"Welcome to System Programming\n";
//Display each iteration of the loop after one second
delay(1000);
//If any key is pressed then it will stop the loop
inreg.h.ah = 0x01;
int86(0x16, &inreg, &outreg);
}
//end of while loop
}
```
