character at a time. When user enter F6 or Ctrl+Z, first while loop terminates. The pointer is then moved to beginning of the file by writing rw_seekg(0, ios::beg). We now read from file character by character till end of the file does not reach. EOF is a macro defined in the file stdio.h whose ASCII value is 26.

```
/*PROG 12.11 FILE COPYING USING GET AND PUT */
#include <iostream.h>
#include <fstream.h>
#include <conio.h>

void main( )
{
    fstream source, dest;
    char sfile[15], dfile[15];
    char ch;
    clscr( );
    cout<< "< Enter the source file name"< <endl;
    cin >> sfile;
    source.open(sfile, ios :: in);
    cout << "< Enter the destination file name"< <endl;
    cin >> dfile;
    dest.open(dfile, ios :: out);
    while(source.eof( ) == - 0)
    {
        source.get(ch);
        dest.put(ch);
    }
    source.close( );
    dest.close( );
}
```

OUTPUT :
Enter the source file name
Hari.txt
Enter the destination file name
Pandey.txt