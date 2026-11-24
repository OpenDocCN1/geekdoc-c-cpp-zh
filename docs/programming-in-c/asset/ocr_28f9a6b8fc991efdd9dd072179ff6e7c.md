difference is that here we have three threads. We can have even an array of threads, but the methodologies are similar. The result of the program is given below.

```
C:\MinGW\bin>thread3
from thread 2 square of number 25 =625
from thread 1 reversed number =963
from thread 3 sum of digits = 31
```

It may be since that thread 2 has only one computation, it finished first. We have seen a similar program in the earlier chapters, but we wrote three functions. In that case the functions were carried out one after another. Here we have written three thread functions which get executed in parallel utilizing the unused power of CPU. What's the advantage? Well, if our computer's hardware offers three processors, then three threads can run simultaneously. And even on a uni-processor, multithreading can offer an advantage. Most programs can't perform very many statements before they need to access the hard disk. The hard disk access is a very slow operation and hence the operating system puts the program to sleep during the wait. In fact, in the case of multiusers systems the operating system assigns the computer's hardware resources to some other program during the wait. But if we have written a multithreaded program, then when one of the threads is waiting for some resource, other threads can continue to execute thus utilizing the scarce CPU power.

# ERROR HANDLING

As with the case of programming in general, we have to anticipate errors while creating threads as well as joining them. Let us modify thread2.c to catch errors while creating threads as well as joining them. Our program statements have to create the threads and if there is an error it should print a message. The two create statements of the program thread2.c have to be modified as given below:

```
if (pthread_create(&th1, NULL, task1, NULL)==-1)
    printf("error - cannot create th1");
if (pthread_create(&th2, NULL, task2, NULL)==-1)
    printf("error - cannot create th2");
```

If creation of thread fails the pthread_create() function returns -1, in which case we print the error message. If not since the thread has already been created by the same statement, the program execution jumps to the next statement.

The two join statements of the program thread2.c have to be modified as given below:

```
if (pthread_join(th1, &output)==-1)
    printf("error - cannot join th1");
if (pthread_join(th2, &output)==-1)
    printf("error - cannot join th2");
```

If joining of thread fails the pthread_join() function returns -1, in which case we print the error message. If not since the thread has been joined already by the same statement, the program execution jumps to the next statement.

The entire program is given below:

```
//Example E19x4.c
```