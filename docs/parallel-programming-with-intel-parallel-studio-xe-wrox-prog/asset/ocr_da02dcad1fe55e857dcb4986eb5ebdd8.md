```
```c
starttime = timeGetTime();
// reset check sum & running total
sum = 0;
total = 0.0;
// Work Loop, do some work by looping VERYBIG times
for( j=0; j<VERYBIG; j++ )
{
  // increment check sum
  sum++ ;
  // Calculate first arithmetic series
  sumx = 0.0;
  for( k=0; k<j; k++ )
    sumx = sumx + (double)k;
  // Calculate second arithmetic series
  sumy = 0.0;
  for( k=j; k>0; k-- )
    sumy = sumy + (double)k;
  if( sumx > 0.0 ) total = total + 1.0 / sqrt( sumx );
  if( sumy > 0.0 ) total = total + 1.0 / sqrt( sumy );
}
// get ending time and use it to determine elapsed time
elapsedtime = timeGetTime() - starttime;
// report elapsed time
printf("Time Elapsed %ld mSecs Total=%lf Check Sum = %ld\\n",
       (int)elapsedtime, total, sum );
}
// return integer as required by function header
return 0;
// ***********************************************************************
```
```

code snippet Chapter3\3-1.cpp

Even novice C programmers should have no problem understanding most of this program; however, it does contain a few lines of code that merit explanation. The program calls the Windows API function `timeGetTime()`, which returns the current system time in milliseconds. By calling this function before and after the main work loop, you can determine the time involved in executing the loop. The time is returned by the function in a `DWORD` type variable. Looking at the start of the program code, you can see that a number of declarations are made:

+   - `#include <stdio.h>`, to enable input and output to and from the program in the usual manner.
+   - `#include <windows.h>`, to enable `DWORD` variable types to be declared.