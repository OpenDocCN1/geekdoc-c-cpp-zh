

```
for ( i=0;i<7;i++){
printf("from thread1 i=%d\n", i);
}
void * task2(void* y){
int j=100, k=0;
while (j!=0){
j=j/2;
printf("from thread2 new value of j=%d\n", j);
}
}
pthread_t th1;
pthread_t th2;
pthread_create(&th1, NULL, task1, NULL);
pthread_create(&th2, NULL, task2, NULL);
void *output;
pthread_join(th1, &output);
pthread_join(th2, &output);
}
```

我们在 main 函数中编写了两个线程函数。多线程是 C11 引入的重要特性之一。然而，目前支持该特性的编译器并不多。支持该特性的编译器是 MinGW。MinGW（Minimalist GNU for Windows，以前称为 mingw32）是 GNU 编译器集合（GCC）和 GNU Binutils 的一个发行版，用于编译原生 Microsoft Windows 应用程序。它随附一组可自由分发的头文件和静态导入库，以便使用 Windows API。这也是 GNU 的 gcc 编译器，可从 http://www.mingw.org 获取。可以从 Internet 免费下载并安装到您的系统中。

在命令提示符中键入以下内容以编译文件。例如，编译上述文件时，在命令提示符中键入了以下内容。

```
C:\\MinGW\\bin>gcc thread1.c -lpthread -o thread1
```

在发出编译指令之前，请确保您位于 bin 目录中。pthread 被定义为一组 C 语言编程类型和过程调用，通过 pthread.h 头文件实现。在 GNU/Linux 中，pthread 函数不包含在标准 C 库中。它们位于 libpthread 中，因此，我们应该添加 -lpthread 来链接我们的程序，如上所示。

在干净编译后，即没有编译错误时，我们可以在命令提示符中执行程序 thread1，如下所示。

```
C:\\MinGW\\bin>thread1
```

程序的结果如下所示：

```
C:\\MinGW\\bin>thread1
from thread1 i=0
from thread1 i=1
from thread1 i=2
from thread1 i=3
from thread1 i=4
from thread1 i=5
from thread1 i=6
from thread2 new value of j=50
from thread2 new value of j=25
from thread2 new value of j=12
from thread2 new value of j=6
from thread2 new value of j=3
from thread2 new value of j=1
from thread2 new value of j=0
```

您注意到了什么？程序运行正常。但有一个问题！CPU 在执行 task2 之前完全执行了 task1。它没有像我们预期的那样在任务之间切换。发生这种情况的原因是大多数函数会非常快地运行代码，以至于第一个线程函数会在第二个线程开始运行之前完成。我们希望给两个线程平等的机会。这是通过使用 Sleep() 函数来实现的，如示例 E19x2 所示。Sleep() 函数使执行等待括号中指定的毫秒数。

```
//Example E19x2.c
#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>
#include<pthread.h>
#include<windows.h>
int main()
{
    void * task1(void* x)
    {
    int i=0;
    for (i=0;i<7;i++)
    Sleep(10);
    printf("from thread1 i=%d\n", i);
    }
    void * task2(void* y){
    int j=0, k=0;
    for(j=1; j<=7; j++){
    Sleep(10);
    k=j*j;
    printf("from thread2 new value of k=%d\n", k);
    }
    pthread_t th1;
    pthread_t th2;
    pthread_create(&th1, NULL, task1, NULL);
    pthread_create(&th2, NULL, task2, NULL);
    void *output;
    pthread_join(th1, &output);
    pthread_join(th2, &output);
}
```

在上面的示例中，我们修改了 task2。它将打印 1 到 7 的平方。一个重要的修改是，在两个线程函数中我们都调用了函数 Sleep(10)。这意味着线程每次都要等待 10 毫秒。要使用 Sleep() 函数，我们必须包含 <windows.h>。引入 Sleep() 函数为两个线程函数提供了 CPU 时间，如程序结果所示。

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

但不要误以为结果总是像上面所示那样。虽然肯定会执行所有编程步骤，但线程获得执行的顺序每次可能不同。例如，当程序再次执行时，获得了以下结果。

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

让我们再编写一个带有三个线程函数的程序。第一个线程函数 task1 反转给定的数字，第二个线程函数 task2 计算另一个数字的平方，第三个线程函数 task3 计算给定数字中各位数字之和。

```
//Example E19x3.c
#include<stdio.h>
#include<stdlib.h>
#include<unistd.h>
#include<pthread.h>
#include<windows.h>
int main()
{
//reversing a number
void * task1(void* x)
{
int n=369;
int r=0;
while (n>0)
{
Sleep(10);
r=r*10+(n%10);
n=n/10;
}
printf("from thread 1 reversed number =%d\n", r);
}
//squaring a number
void * task2(void* x)
{
int p=25;
long int sq;
sq=p*p;
printf("from thread 2 square of number 25 =%ld\n", sq);
}
//finding sum of digits in a number
void * task3(void* y)
{
int sum=0;
long num=98743;
while (num >0)
{
Sleep(10);
sum=sum+(num%10);
num=num/10;
}
printf("from thread 3 sum of digits = %d\n", sum);
}
pthread_t th1;
pthread_t th2;
pthread_t th3;
pthread_create(&th1, NULL, task1, NULL);
pthread_create(&th2, NULL, task2, NULL);
pthread_create(&th3, NULL, task3, NULL);
void *output;
pthread_join(th1, &output);
pthread_join(th2, &output);
pthread_join(th3, &output);
}
```

您可以在程序中看到，将每个线程的信息存储在 pthread_t 数据结构中、创建线程和连接线程等操作以类似的方式进行。区别在于这里我们有三个线程。我们甚至可以有一个线程数组，但方法是相似的。程序的结果如下所示。

```
C:\MinGW\bin>thread3
from thread 2 square of number 25 =625
from thread 1 reversed number =963
from thread 3 sum of digits = 31
```

可能是因为线程 2 只有一个计算，所以它先完成。我们在前面的章节中见过类似的程序，但我们编写了三个函数。在那种情况下，函数是一个接一个执行的。在这里，我们编写了三个线程函数，它们并行执行，利用 CPU 的未使用能力。有什么优势？嗯，如果我们的计算机硬件提供三个处理器，那么三个线程可以同时运行。即使在单处理器上，多线程也可以提供优势。大多数程序在需要访问硬盘之前无法执行很多语句。硬盘访问是一个非常缓慢的操作，因此操作系统在等待期间将程序挂起。事实上，在多用户系统的情况下，操作系统在等待期间将计算机的硬件资源分配给其他程序。但是，如果我们编写了多线程程序，那么当一个线程正在等待某个资源时，其他线程可以继续执行，从而利用宝贵的 CPU 算力。

## 错误处理

与一般编程的情况一样，我们在创建线程和连接线程时也必须预料到错误。让我们修改 thread2.c 以在创建线程和连接线程时捕获错误。我们的程序语句必须创建线程，如果发生错误，它应该打印一条消息。程序 thread2.c 中的两个创建语句必须修改如下：

```
if (pthread_create(&th1, NULL, task1, NULL)==-1)
    printf("error - cannot create th1");
if (pthread_create(&th2, NULL, task2, NULL)==-1)
    printf("error - cannot create th2");
```

如果线程创建失败，pthread_create() 函数返回 -1，在这种情况下我们打印错误消息。如果没有，由于线程已由同一语句创建，程序执行跳转到下一条语句。

程序 thread2.c 中的两个连接语句必须修改如下：

```
if (pthread_join(th1, &output)==-1)
    printf("error - cannot join th1");
if (pthread_join(th2, &output)==-1)
    printf("error - cannot join th2");
```

如果线程连接失败，pthread_join() 函数返回 -1，在这种情况下我们打印错误消息。如果没有，由于线程已由同一语句连接，程序执行跳转到下一条语句。

完整的程序如下所示：

```
//Example E19x4.c
```

