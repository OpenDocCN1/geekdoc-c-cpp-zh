Data read from file
Person1
Name := HARI
Age := 24
Sex := m
Person2
Name := MAN
Age := 26
Sex := M
Person3
Name := RANJANA
Age := 23
Sex := F

EXPLANATION : In the program we have an array of objects d of size 3 of class person type. We run the for loop and take values for data members for all three objects using function input. The objects are then stored in the file using function read. In the next for loop we read objects from file and display using write.

```
/* PROG 12.26 READING AND WRITING ARRAY */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main( )
{
fstream file;
int a[10], i;

clscr( );

file.open("arr.txt",ios : in|ios : out);
for(i=0;i<9;i++ )
a[i]=i+1 ;

file.write((char *)&a,sizeof(a));
cout << "Array is" < endl;
for(i=0;i<9;i++ )
cout << endl << " " << a[i];
cout < endl;
```