| Line | Prog 9-33a.c Using library function | Prog 9-33b.c Using interrupt programming |
| :--- | :--- | :--- |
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
| | Output window (Turbo C 3.0) | |
| | The character is: A | |
| | Remarks: | |
| | • The program calls a DOS routine to implement the functionality of the putch function | |
| | • The routine that writes a character onto the screen has service number 2 | |
| | • The service number is placed in the AH register by assigning 2 to inregs.h.ah before the interrupt is called | |
| | • Refer Appendix D to see that the character to be written is placed in the DL register | |
| | • In the given code, the character 'A' is placed in the DL register by assigning 'A' to inregs.h.dl | |

Program 9-33 | A program that illustrates the usage and the implementation of the function putch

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

Program 9-34 | A program that illustrates the usage and the implementation of the function puts