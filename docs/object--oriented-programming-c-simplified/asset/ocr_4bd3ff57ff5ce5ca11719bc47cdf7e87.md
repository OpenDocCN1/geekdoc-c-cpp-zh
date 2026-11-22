```
```cpp
if(ch == '\n');
lines + +;
count + + ;
}
cout << "Number of characters :=" << count-lines-1 < endl;
cout << "Number of line := " << lines << endl;
file.close();
}
```
```

OUTPUT :
Enter some text
One
Two
Three
Four
Number of characters = 15
Number of lines = 4

EXPLANATION : For counting the number of lines we check for `\n` and for counting number of characters we count all characters in **while** by incrementing **count** in each iteration. In the end when **while** loop terminates **count** will be one more than total number of characters. It also includes number of `\n` characters. So in the end number of characters is displayed as **count-line-1**.

```
```cpp
/* PROG 12.17 DEMO OF IOS : :NOCREATE FLAG */
#include <iostream.h>
#include <fstream.h>
#include <stdlib.h>
#include <conio.h>

void main( )
{
fstream file;
clscr( );
file.open("silly.jos : nocreate);
if(file.fail( )
{
cout << "File opening error" < endl;
exit(0);
}
}
```
```

OUTPUT :
File opening error