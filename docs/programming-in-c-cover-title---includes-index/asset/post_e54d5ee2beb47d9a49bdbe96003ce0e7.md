

| Line | Prog 9-32a.c Using library function | Prog 9-32b.c Using interrupt programming |
| :--- | :--- | :--- |
| 1 | //Reading a character using the function getche | //Implementing the function getche using the interrupt programming |
| 2 | #include<stdio.h> | #include<stdio.h> |
| 3 | #include<conio.h> | #include<conio.h> |
| 4 | #include<dos.h> | #include<dos.h> |
| 5 | main() | char mygetche(); |
| 6 | { | main() |
| 7 | char ch; | { |
| 8 | clrscr(); | char ch; |
| 9 | printf("Enter a character:\n"); | clrscr(); |
| 10 | ch=getche(); | printf("Enter a character:\n"); |
| 11 | printf("\nThe character that you entered is %c",ch); | ch=mygetche(); |
| 12 | } | printf("\nThe character that you entered is %c",ch); |
| 13 | | } |
| 14 | | char mygetche() |
| 15 | | { |
| 16 | | union REGS inregs, outregs; |
| 17 | | inregs.h.ah=1; |
| 18 | | int86(0x21,&inregs,&outregs); |
| 19 | | return outregs.h.al; |
| 20 | | } |

| Output window (Turbo C 3.0) | |
| Enter a character: H | |
| The character that you entered is H | |

- The program calls a DOS routine that reads a character from the standard input with echo
- The DOS routines are grouped together under the interrupt number 0x21 in hexadecimal (i.e. 16 in decimal)
- There are a number of services available under this interrupt like read a character, write a character on the screen, write a character to the printer, get machine name, create directory, rename directory, delete file, etc.
- These service routines have a service number associated with them. The associated service number is to be placed in the AH register before the interrupt is called
- Refer Appendix D for an elaborated description of DOS services
- The function call intdos(&inregs, &outregs); can also be written as int86(0x21, &inregs, &outregs);

### Program 9-32 | A program that illustrates the usage and the implementation of the function getche

| Line | Prog 9-33a.c Using library function | Prog 9-33b.c Using interrupt programming |
| :--- | :--- | :--- |
| 1 | //Printing the character using the function putch | //Implementing the function putch using the interrupt programming |
| 2 | #include<stdio.h> | #include<stdio.h> |
| 3 | #include<conio.h> | #include<conio.h> |
| 4 | #include<dos.h> | #include<dos.h> |
| 5 | main() | myputch(); |
| 6 | char ch; | main() |
| 7 | clrscr(); | { |
| 8 | printf("The character is \n"); | char ch; |
| 9 | putch('A'); | clrscr(); |
| 10 | } | printf("The character is \n"); |
| 11 | | myputch(); |
| 12 | | } |
| 13 | | myputch() |
| 14 | | { |
| 15 | | union REGS inregs, outregs; |
| 16 | | inregs.h.ah=2; |
| 17 | | inregs.h.dl='A'; |
| 18 | | intdos(&inregs, &outregs); |
| 19 | | } |

| Output window (Turbo C 3.0) | |
| The character is: A | |

Remarks:
- The program calls a DOS routine to implement the functionality of the putch function
- The routine that writes a character onto the screen has service number 2
- The service number is placed in the AH register by assigning 2 to inregs.h.ah before the interrupt is called
- Refer Appendix D to see that the character to be written is placed in the DL register
- In the given code, the character 'A' is placed in the DL register by assigning 'A' to inregs.h.dl

### Program 9-33 | A program that illustrates the usage and the implementation of the function putch

| Line | Prog 9-34.c Using library function | Output window (Turbo C 3.0) |
| :--- | :--- | :--- |
| 1 | //Printing a string on the screen by using the interrupt programming | Interrupt Programming |
| 2 | #include<stdio.h> | Remarks: |
| 3 | #include<conio.h> | • The service number of the DOS routine that prints a string on the screen is 9. It is to be placed in the AH register before the interrupt is called; thus 9 is assigned to inregs.h.ah |
| 4 | #include<dos.h> | • The segment:offset address of the string that is to be printed is to be placed in the DX register |
| 5 | main() | • ch points to the base address of the string that is to be printed |
| 6 | { | • Thus, ch is assigned to inregs.x.dx. But, since ch is of type char*, it has to be explicitly type casted to unsigned int before assigning to inregs.x.dx |
| 7 | union REGS inregs, outregs; | • The program prints a string on the screen without using the print and puts function |
| 8 | char *ch="Interrupt Programming"; | |
| 9 | clrscr(); | |
| 10 | inregs.h.ah=9; | |
| 11 | inregs.x.dx=(unsigned int)ch; | |
| 12 | intdos(&inregs,&outregs); | |
| 13 | } | |

### Program 9-34 | A program that illustrates the usage and the implementation of the function puts

| Line | Prog 9-35.c Using library function | Output window (Turbo C 3.0) |
| :--- | :--- | :--- |
| 1 | //Getting the machine name using the interrupt programming | The name of the machine is COMP2 |
| 2 | #include<stdio.h> | Remarks: |
| 3 | #include<conio.h> | • The service number of the DOS routine |
| 4 | #include<alloc.h> | that get the machine name is 5E |
| 5 | #include<dos.h> | • Thus, the hexadecimal value 5E is placed |
| 6 | char * machinename(); | in the AH register by assigning the value |
| 7 | main() | to inregs.h |
| 8 | { | • The service routine also expects the base |
| 9 | clrscr(); | address of a 16-byte buffer (i.e. character |
| 10 | printf("The name of the machine is %s", machinename()); | array) in which the machine name |
| 11 | } | will be placed to be assigned to the DX |
| 12 | char * machinename() | register |
| 13 | { | • Instead of the function call intdos(inregs, |
| 14 | union REGS inregs, outregs; | outregs); the function call int86(0x21, inregs, |
| 15 | char *ch=(char *)malloc(16); | outregs); can also be used |
| 16 | inregs.h.ah=0x5E; | |
| 17 | inregs.x.dx=(unsigned int)ch; | |
| 18 | intdos(inregs, outregs); | |
| 19 | return ch; | |
| 20 | } | |

### Program 9-35 | A program that illustrates the usage of the interrupt programming to get the machine name

| Line | Prog 9-36.c Using library function | Output window (Turbo C 3.0) |
| :--- | :--- | :--- |
| 1 | //Mouse Programming using interrupt programming | Developing the mouse support |
| 2 | #include<stdio.h> | [Image: Box with arrow] Mouse Cursor |
| 3 | #include<conio.h> | |
| 4 | #include<dos.h> | |
| 5 | intmouse(); | |
| 6 | showmouseptr(); | |
| 7 | union REGS inregs, outregs; | |
| 8 | main() | Remarks: |
| 9 | { | • The interrupt number for developing |
| 10 | clrscr(); | the mouse support is 0x33 |
| 11 | printf("Developing the mouse support\n"); | • The program implements only two services, i.e. initialize the mouse support |
| 12 | intmouse(); | and show the mouse pointer |
| 13 | getch(); | |
| 14 | } | |
| 15 | intmouse() | |
| 16 | { | |
| 17 | inregs.x.ax=0; | |
| 18 | int86(0x33, inregs, outregs); | |
| 19 | if(outregs.x.ax==0) | |
| 20 | printf("Mouse not supported by the system"); | |
| 21 | else | |
| 22 | showmouseptr(); | |
| 23 | } | |
| 24 | showmouseptr() | • Refer Appendix D and implement other services to read the position and button status of the mouse, to define the horizontal and the vertical cursor range, to change the shape of the cursor, etc |
| 25 | { | |
| 26 | inregs.x.ax=1; | |
| 27 | int86(0x33,&inregs,&outregs); | |
| 28 | } | |

### Program 9-36 | A program that illustrates the usage of the interrupt programming to provide mouse support

## 9.10 Enumerations

In C language, enumerations provide another way to create user-defined types. An enumeration type is designed for the objects that can have a limited set of values. For example, consider an application in which we want a variable to hold a Boolean value. We can create an enumeration type BOOL that has two values FALSE and TRUE. The values FALSE and TRUE are known as enumeration constants. The variables of type BOOL can either have value FALSE or TRUE (i.e. Boolean value). Note that the values FALSE and TRUE are not the strings, but are integer constants. The compiler internally associates an integer value each with the names FALSE and TRUE. Thus, any operation that is applicable on an integer constant can be applied on them and any operation that is applicable on a variable of integer type can be applied on a variable of type BOOL. Since the integer values are represented by the names, the enumeration type helps in making the programs more readable. The important points about enumerations are as follows:

- Definition of an enumeration type: The general form of an enumeration-type definition is:
  [storage_class_specifier][type_qualifier] enum (tag_name) {enumeration-list}[identifier=initializer,...];
  The important points about definition of an enumeration type are as follows:
  - The terms enclosed within the square brackets are optional and might not be present in the definition of an enumeration type. The terms shown in **bold** are mandatory parts of an enumeration definition.
  - An enumeration definition consists of a keyword enum, followed by an optional identifier name known as enumeration tag-name and a comma-separated list of enumerators enclosed within braces. All the enumerators present in the enumeration list forms an enumeration set.
  - An enumerator is an identifier that can hold an integer value. It is also known as the enumeration constant. An integer value can optionally be assigned to an enumerator, e.g. in the enumeration-type definition enum BOOLEAN {true=1, false=0};, the integer constants 1 and 0 are assigned to the enumerators true and false, respectively.
  - The names of the enumerators in the enumeration list must be unique.
  - The values assigned to enumerators in the enumeration list need not be unique, e.g. the enumeration definition enum COLORS {red=2, green=1, yellow=1}; is perfectly valid.
  - Each enumeration constant has a scope that begins just after its appearance in the enumeration list. Due to this rule, the enumeration definition enum COLORS {red=2, green=red, yellow=green}; is perfectly valid.
  - Each enumerator in an enumeration list names a value. The enumeration constants are like symbolic constants except that their values are set automatically. By default, the first enumerator has the value 0. Each subsequent enumerator, if not

