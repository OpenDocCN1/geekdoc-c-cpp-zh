

```
printf("error - cannot create th1");
if (pthread_create(&th2, NULL, task2, NULL)==-1)
    printf("error - cannot create th2");
void *output;
if (pthread_join(th1, &output)==-1)
    printf("error - cannot join th1");
if (pthread_join(th2, &output)==-1)
    printf("error - cannot join th2");
}
```

程序的结果如下：

```
The result of Program
Result of Program
C:\MinGW\bin>thread6
from thread i=0
from thread2
the number 16 is an even number
from thread1 i=1
from thread2
from thread1 i=2
from thread2
the number 14 is an even number
from thread1 i=3
from thread2
from thread2
the number 12 is an even number
from thread1 i=4
from thread2
from thread1 i=5
from thread2
the number 10 is an even number
from thread1 i=6
from thread2
from thread2
the number 8 is an even number
from thread2
from thread2
the number 6 is an even number
from thread2
from thread2
the number 4 is an even number
from thread2
from thread2
the number 2 is an even number
from thread2
```

程序的结果证实了细粒度线程。

## 摘要

多线程编程是 C11 标准的一项重要改进。由于多核处理器的普及，对多线程编程的兴趣正在迅速增长。除了 PC，智能手机和平板电脑现在也使用多核处理器。虽然四核正在变得流行，但双核系统现在更为常见。在多核处理器中，多个处理器可以被分配来执行程序的不同部分。当程序将任务拆分到独立线程时，多核系统可以并行运行这些线程。本章讨论了操作系统和内核的作用。我们讨论了单用户、多用户、分时和多任务操作系统。线程是一段可以在进程或程序上下文中独立运行的代码。程序可以被视为一组线程。我们讨论了如何创建多个线程。我们还了解到，需要连接线程，以避免在某个线程终止之前执行终止。我们介绍了 Sleep() 函数，以便给程序中的每个线程一个公平的机会。我们讨论了如何处理创建和连接线程时的错误。最后，我们讨论了线程同步。这将通过提供互斥锁来保护重要数据。

## 复习问题

- 1. 判断正误：
  - (a) 线程只不过是一个进程。
  - (b) 一个进程可能由若干个独立线程组成。
  - (c) pthread_create 接受两个参数。
  - (d) POSIX 线程作为标准发布。
  - (e) pthread 是在实现多线程的 C 程序中需要包含的头文件的名称。
  - (f) 编译线程程序时必须指定 –pthread。
  - (g) 程序中使用的 _a_lock 是一个关键字。
  - (h) 在线程执行开始前使用解锁互斥量。
  - (i) 每个互斥锁语句都应该有对应的解锁语句。
  - (j) 互斥对象允许多个线程同时访问资源。
  - (k) 信号量对象一次只允许一个线程访问资源。
  - (l) 有信号状态不允许访问对象访问和修改数据。
  - (m) 无信号状态不允许访问对象访问和修改数据。
- 2. 计算程序的预期结果，然后通过执行程序验证正确性。
  - (i)
  ```c
  //Example E19x7.c
  #include<stdio.h>
  #include<stdlib.h>
  #include<unistd.h>
  #include<time.h>
  #include<pthread.h>
  #include<Windows.h>
  int main()
  {
  pthread_mutex_t a_lock=PTHREAD_MUTEX_INITIALIZER;
  void * task1(void* x)
  {
  int i=0;
  for ( i=0;i<11;i++){
  Sleep(1000);
  pthread_mutex_lock(&a_lock);
  printf("from thread1 %d\n", i%3);
  pthread_mutex_unlock(&a_lock);
  }
  }
  void * task2(void* y){
  int j=0;
  for (j=9; j>0; j--){
  Sleep(1000);
  pthread_mutex_lock(&a_lock);
  printf("from thread2 %d\n", j/2);
  pthread_mutex_unlock(&a_lock);
  }
  }
  pthread_t th1;
  pthread_t th2;
  if (pthread_create(&th1, NULL, task1, NULL)==-1)
  printf("error - cannot create th1");
  if (pthread_create(&th2, NULL, task2, NULL)==-1)
  printf("error - cannot create th2");
  void *output;
  if (pthread_join(th1, &output)==-1)
  printf("error - cannot join th1");
  if (pthread_join(th2, &output)==-1)
  printf("error - cannot join th2");
  printf("error - cannot join th2");
  }
  ```
  - (ii)
  ```c
  //Example E19x8.c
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
  for ( i=0;i<7;i++){
  Sleep (10);
  }
  }
  void * task2(void* y){
  int j=0, k=0;
  for(j=1; j<=7; j++){
  Sleep(10);
  k=j*;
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
- 3. 编写以下程序，使用 Sleep()、错误检查和互斥量：
  - (i) Thread1=计算前 10 个自然数的和，Thread2=生成乘法表。
  - (ii) Thread1=将给定数字按升序排序，将给定数字按降序排序。

## 附录 1

### 字符的 ASCII 值

| ASCII 值 | 字符 | ASCII 值 | 字符 | ASCII 值 | 字符 | ASCII 值 | 字符 |
|---|---|---|---|---|---|---|---|
| 000 | NUL | 032 | 空格 | 064 | @ | 096 | ` |
| 001 | SOH | 033 | ! | 065 | A | 097 | a |
| 002 | STX | 034 | " | 066 | B | 098 | b |
| 003 | ETX | 035 | # | 067 | C | 099 | c |
| 004 | EOT | 036 | $ | 068 | D | 100 | d |
| 005 | ENQ | 037 | % | 069 | E | 101 | e |
| 006 | ACK | 038 | & | 070 | F | 102 | f |
| 007 | BEL | 039 | ' | 071 | G | 103 | g |
| 008 | BS | 040 | ( | 072 | H | 104 | h |
| 009 | HT | 041 | ) | 073 | I | 105 | i |
| 010 | LF | 042 | * | 074 | J | 106 | j |
| 011 | VT | 043 | + | 075 | K | 107 | k |
| 012 | FF | 044 | , | 076 | L | 108 | l |
| 013 | CR | 045 | - | 077 | M | 109 | m |
| 014 | SO | 046 | . | 078 | N | 110 | n |
| 015 | SI | 047 | / | 079 | O | 111 | o |
| 016 | DLE | 048 | 0 | 080 | P | 112 | p |
| 017 | DC1 | 049 | 1 | 081 | Q | 113 | q |
| 018 | DC2 | 050 | 2 | 082 | R | 114 | r |
| 019 | DC3 | 051 | 3 | 083 | S | 115 | s |
| 020 | DC4 | 052 | 4 | 084 | T | 116 | t |
| 021 | NAK | 053 | 5 | 085 | U | 117 | u |
| 022 | SYN | 054 | 6 | 086 | V | 118 | v |
| 023 | ETB | 055 | 7 | 087 | W | 119 | w |
| 024 | CAN | 056 | 8 | 088 | X | 120 | x |
| 025 | EM | 057 | 9 | 089 | Y | 121 | y |
| 026 | SUB | 058 | : | 090 | Z | 122 | z |
| 027 | ESC | 059 | ; | 091 | [ | 123 | { |
| 028 | FS | 060 | < | 092 | \\ | 124 | \| |
| 029 | GS | 061 | = | 093 | ] | 125 | } |
| 030 | RS | 062 | > | 094 | ^ | 126 | ~ |
| 031 | US | 063 | ? | 095 | _ | 127 | DEL |

注意：前 32 个字符和最后一个字符是控制字符，无法打印。

## 附录 2 运算符优先级

| 运算符 | 结合方向 |
| :--- | :--- |
| () [] -> . (点) | 从左到右 |
| ! - ++ -- (一元) + - * &(地址) sizeof | 从右到左 |
| * / % (取模) | 从左到右 |
| (二元)+ - (减) | 从左到右 |
| << >> | 从左到右 |
| < <= > >= | 从左到右 |
| == != | 从左到右 |
| & (按位与) | 从左到右 |
| ^ | 从左到右 |
| \| | 从左到右 |
| && | 从左到右 |
| \|\| | 从左到右 |
| ?: | 从右到左 |
| = += -= *= /= %= &= ^= \|= <<= >>= | 从右到左 |
| , (逗号) | 从左到右 |

## 附录 3

### C 语言标准的 2011 年修订

#### 背景

美国国家标准学会 (ANSI) 于 1989 年为 C 语言制定了一项标准，旨在达成对语言特性的共同理解，并保持语言的统一性、质量和可移植性。该标准于 1990 年由国际标准化组织 (ISO) 和国际电工委员会 (IEC) 共同采用，标准号为 ISO/IEC 9899: 1990。此后于 1999 年修订为 ISO/IEC 9899: 1999。这些标准版本分别通称为 C90 和 C99。

#### C99 标准的问题

C99 是 C 标准的先前版本，引入了一些新特性，包括：

- 可变长度数组
- 指定初始化器
- 类型泛型数学库
- 新数据类型：long long、_Complex 和 _Bool
- restrict 指针
- 变量声明交错
- 内联函数
- 以 // 开头的单行注释

然而，其中许多特性至今尚未被采纳。这是为什么呢？一种观点是，其中一些强制性特性在某些平台上难以实现。也许在 20 世纪 90 年代末，C 和 C++ 标准委员会之间缺乏协调。现在两个委员会之间的合作要好得多，这促成了 2011 年 C 和 C++ 修订标准的发布。现在我们有了 C11 和 C++ 11，这两个标准均由 ISO/IEC 发布。以下给出了 C11 关键字列表。随后将讨论 C11 的一些新特性，以及后来的 C99。

