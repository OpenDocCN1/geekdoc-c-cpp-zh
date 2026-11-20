functions read or write the disk sectors successfully then they return 0, otherwise they return -1.

# Program # 13

Write a program that reads the disk sectors into a buffer.

# Program

```
#include <stdio.h>
#include <conio.h>
#include <dos.h>
#include<iostream.h>
void main()
{
int i, status, char_read, drive = 0;
int nsects = 1; //Number of sectors to read
int lsector = 0; //Beginning logical sector
char buffer[512]; //Memory address where the data is to
//be read
cout<<"Insert a diskette into drive A and press any key\n";
getch();
status = absread(drive, nsects, lsector, &buffer);
if(status == -1) //if returns -1 then error occurs in reading
perror("Reading Error");
else
{
cout<<"Disk Sectors have successfully read";
for (i = 0; i < 80; i++) //to display the read sectors
{
char_read = buffer[i];
putchar(char_read); //display the read sectors
} //end of for loop
} //end of else
getch(); //press any key to exit program
}
```