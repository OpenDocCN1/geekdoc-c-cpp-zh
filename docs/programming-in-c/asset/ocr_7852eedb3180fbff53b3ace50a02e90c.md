In the above Example we modified task2. It will print the squares of 1 to 7. An important modification is that in both the thread functions we have called a function Sleep(10). This means that the thread has to wait 10 milliseconds each time. To use the Sleep() function we have to include <windows.h>. Introduction of the Sleep() function provides CPU time for both thread functions as the result of the program indicates.

```
C:\MinGW\bin>thread2
from thread2 new value of k=1
from thread1 i=0
from thread2 new value of k=4
from thread1 i=1
from thread1 i=2
from thread2 new value of k=9
from thread1 i=3
from thread1 i=4
from thread2 new value of k=16
from thread2 new value of k=25
from thread1 i=5
from thread1 i=6
from thread2 new value of k=36
from thread2 new value of k=49
from thread2 new value of k=49
```

But don't be under the impression that the result will always be like that shown above. Although definitely all the programmed steps will be executed, the order in which the threads will get executed can be different each time. For instance, when the program was executed again, the following result was obtained.

```
C:\MinGW\bin>thread2
from thread1 i=0
from thread2 new value of k=1
from thread2 new value of k=4
from thread1 i=1
from thread2 new value of k=9
from thread2 new value of k=16
from thread1 i=2
from thread2 new value of k=25
from thread1 i=3
from thread1 i=4
from thread2 new value of k=36
from thread1 i=5
from thread2 new value of k=49
from thread2 new value of k=49
```

Let us write one more program with three thread functions. The first thread function task1 reverses a given number, the second thread function task2 find the square of another number and third thread function task3 finds the sum of the digits in a given number.

```
//Example E19x3.c
#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>
#include<pthread.h>
```