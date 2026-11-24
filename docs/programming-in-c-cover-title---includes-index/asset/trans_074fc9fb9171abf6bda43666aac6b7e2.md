

```c
b=a/SQUARE(2);
printf("The value of b is %d", b);
}
```

- 51.
```c
#define SQUARE(x) (x*x)
main()
{
int a=5,b;
b=SQUARE(a+2);
printf("The value of b is %d", b);
}
```

- 52.
```c
#define SQUARE(x) ((x)*(x))
main()
{
int a=5,b;
b=SQUARE(a+2);
printf("The value of b is %d", b);
}
```

- 53.
```c
#define SQUARE(x) ((x)*(x))
main()
{
int a=2,b;
b=SQUARE(++a);
printf("The value of b is %d", b);
}
```

- 54.
```c
#define SQUARE(x) ((x)*(x))
main()
{
int a=2,b=4;
if(SQUARE(a)==b)
printf("Square of a is equal to b");
else
printf("Square of a is not equal to b");
}
```

- 55.
```c
#define SWAP(a,b) a^=b;b^=a;a^=b;
main()
{
int a=20,b=10;
printf("The values of a and b before swap are %d %d\n",a,b);
SWAP(a,b);
printf("The values of a and b after swap are %d %d\n",a,b);
}
```

- 56.
```c
#define SWAP(a,b) a^=b;b^=a;a^=b;
main()
{
int a=20,b=10;
printf("Swap the values of a and b only if a is greater than b");
if(a>b)
SWAP(a,b);
else
printf("Values are not swapped");
printf("Resultant values of a and b are %d %d", a, b);
}
```

- 57.
```c
#define SWAP(a,b) a^=b; b^=a; a^=b
main()
{
int a=20,b=10;
printf("Swap the values of a and b only if a is greater than b\n");
if(a>b)
SWAP(a,b);
else
printf("Values are not swapped\n");
printf("Resultant values of a and b are %d %d",a,b);
}
```

- 58.
```c
#define SWAP(a,b) a^=b^=a^=b
main()
{
int a=20,b=10;
printf("Swap the values of a and b only if a is greater than b\n");
if(a>b)
SWAP(a,b);
else
printf("Values are not swapped\n");
printf("Resultant values of a and b are %d %d",a,b);
}
```

- 59.
```c
#define VALUE 100
main()
{
int MAXVALUE=1000;
printf("The VALUE is %d",MAXVALUE);
}
```

- 60.
```c
#define STR(x) #x
main()
{
printf(STR(Hello Readers!!));
}
```

- 61.
```c
#define STR(x) #x
main()
{
printf(STR(Hello       Readers!!));
}
```

- 62.
```c
#define STR(x) #x
main()
{
printf(STR(       Hello Readers!!       ));
}
```

- 63.
```c
#define STR(x) #x
main()
{
    printf(STR(Hello "Read"ers!!));
}
```

- 64.
```c
#define STR(x,y,z) ##x##y##z
main()
{
    char str[30]=STR(THE,C,PREPROCESSOR);
    char str2[30]=STR(THE,C,COMPILER);
    puts(str);
    puts(str2);
}
```

- 65.
```c
#define STR(x) #x
#include STR(stdio.h)
main()
{
    printf("Third form of include directive");
}
```

- 66.
```c
#define PASTE(tk1,tk2) tk1##tk2
main()
{
    int var1=100;
    printf("The value of var1 is %d",PASTE(var,1));
}
```

- 67.
```c
#define PASTE(tk1,tk2) tk1##tk2
main()
{
    int var1=100,var2=200,var3=300;
    int i;
    for(i=1;i<=3;i++)
        printf("The value of var%d is %d\n",i,PASTE(var,i));
}
```

- 68.
```c
#define PASTE(tk1,tk2) tk1##tk2
main()
{
    int var1[]={100,200,300};
    int i;
    for(i=0;i<=2;i++)
        printf("The value of var%d is %d\n",i,PASTE(var,i[]));
}
```

- 69.
```c
#define p(x,y,z) x##y##z
main()
{
    int arr[]={p(2,3,4), p(5,6), p(6,7), p(8,9), p(10,.), p(11,));i;
    for(i=0;i<6;i++)
        printf("%d ",arr[i]);
}
```

- 70.
```c
#define CONST 100
#undef CONST
main()
{
    printf("The value of CONST is %d",CONST);
}
```

- 71.
```c
#define CONST 100
#undef VAR
main()
{
    printf("The value of CONST is %d",CONST);
}
```

- 72.
```c
#define CONST 100
main()
{
    printf("The value of CONST is %d",CONST);
    #undef CONST
}
```

- 73.
```c
#define CONST 100
main()
{
    printf("The value of CONST is %d",CONST);
}
#undef CONST
```

- 74.
```c
#define CONST 100
main()
{
    #define CONST 10
    printf("The value of CONST is %d",CONST);
}
```

- 75.
```c
#define VER 1
main()
{
    #ifdef VER
    printf("Place code corresponding to version 1");
    #else
    printf("Place code corresponding to version other than 1");
    #endif
}
```

- 76.
```c
#define VER 1
main()
{
    #ifdef VER
    printf("Place code corresponding to version 1");
    #else
    WILL IT BE A COMPILATION ERROR??
    #endif
}
```

- 77.
```c
#define VER 1
main()
{
    #if VER==1
    printf("Place code corresponding to version 1");
    #else
    printf("Place code corresponding to version other than 1");
    #endif
}
```

- 78.
```c
#define VER 1
main()
{
    #if VER-1
    printf("Place code corresponding to version 1");
    #else
    printf("Place code corresponding to version other than 1");
    #endif
}
```

- 79.
```c
#define VER 1
main()
{
    int a=1;
    #if a==VER
    printf("Place code corresponding to version 1");
    #else
    printf("Place code corresponding to version other than 1");
    #endif
}
```

- 80.
```c
#define VER 1
main()
{
    const int a=1;
    #if a==VER
    printf("Place code corresponding to version 1");
    #else
    printf("Place code corresponding to version other than 1");
    #endif
}
```

- 81.
```c
main()
{
    #ifdef WINDOWS
    PLACE CODE FOR WINDOWS OPERATING SYSTEM
    #elif defined(LINUX)
    PLACE CODE FOR LINUX OPERATING SYSTEM
    #else
    #error OPERATING SYSTEM IS NOT KNOWN
    #endif
}
```

- 82.
```c
main()
{
/* The C PREPROCESSOR
/* THERE ARE VARIOUS DIRECTIVES*/
PRAGMA IS ONE OF THEM*/
printf("The C PREPROCESSOR");
}
```

- 83.
```c
#pragma option -C
main()
{
/* The C PREPROCESSOR
/* THERE ARE VARIOUS DIRECTIVES*/
PRAGMA IS ONE OF THEM*/
printf("The C PREPROCESSOR");
}
```

- 84.
```c
int req_var_value;
func()
{
printf("This function setups the prerequisites of function main\n");
req_var_value=200;
}
#pragma startup func
main()
{
printf("This is main\n");
printf("The requisite value of variable is %d",req_var_value);
}
```

- 85.
```c
#define size_of(data) ((char *)(&data+1)-(char *)(&data))
main()
{
int INT;
char CHAR;
float FLOAT;
double DOUBLE;
printf("Size of int: %d\n",size_of(INT));
printf("Size of char: %d\n",size_of(CHAR));
printf("Size of float: %d\n",size_of(FLOAT));
printf("Size of double: %d\n",size_of(DOUBLE));
}
```

## 选择题

- 86. 将用高级语言编写的程序转换为用另一种高级语言编写的等效程序的翻译器是
  - a. 解释器
  - b. 编译器
  - c. 汇编器
  - d. 预处理器

- 87. 预处理是翻译的一个阶段，发生在
  - a. 编译之前
  - b. 编译之后
  - c. 编译之后但链接之前
  - d. 以上都不是

- 88. 以下哪些即使在字符串字面量中也会被替换？
  - a. 宏名称
  - b. 二字符序列
  - c. 三字符序列
  - d. 以上都不是

- 89. 在函数式宏调用和函数调用中，哪一个在时间上更高效？
  - a. 函数式宏调用
  - b. 函数调用
  - c. 两者耗时相同
  - d. 以上都不是

- 90. 以下代码片段执行后的结果是：
  ```c
  main(){
  puts("Hello." "Readers!");
  ```
  - a. 编译错误
  - b. Hello
  - c. Readers!!
  - d. 以上都不是

- 91. 以下代码片段执行后的结果是：
  ```c
  #define puts printf
  main(){
  puts("Hello." "Readers!");
  ```
  - a. 编译错误
  - b. Hello
  - c. Readers!!
  - d. 以上都不是

- 92. 以下代码片段执行后的结果是：
  ```c
  #define int char
  main(){
  int a=4;
  printf("%d",sizeof(a));
  ```
  - a. 编译错误
  - b. 1
  - c. 2
  - d. 以上都不是

- 93. 以下代码片段执行后的结果是：
  ```c
  #define sizeof main(){
  int a=4;
  printf("%d",sizeof(a));
  ```
  - a. 编译错误
  - b. 1
  - c. 2
  - d. 4

- 94. 以下代码片段执行后的结果是：
  ```c
  #define a 10
  void fun();
  main()
  {
  fun();
  printf("%d",a);
  fun()
  {
  #undef a
  #define a 50
  }
  ```
  - a. 编译错误
  - b. 10
  - c. 50
  - d. 以上都不是

- 95. 如果在 16 位 DOS 环境中执行以下代码片段，输出将是
  ```c
  #define cp char*
  typedef char* cp_t;
  main(){
  cp t,p,q2;
  cp p3,p4;
  printf("%d %d\n",sizeof(p), sizeof(q2));
  printf("%d %d",sizeof(p3), sizeof(p4));
  }
  ```
  - a. 2 2
  - b. 22
    21
  - c. 21
  - d. 21
    22

## 代码片段的输出和解释

- 31. 前三个元素是：1 2 3

  解释：
  源文件包含类似 ??=、??(、??)、??< 和 ??> 的三字符序列。在翻译的第一阶段，这些三字符序列会被 Borland 三字符处理器 TRIGRAPH.EXE 替换为其字符等价项 #、[、]、{ 和 }。

- 32. 前三个元素是：1 2 3

  解释：
  二字符序列会被替换为其字符等价项。二字符序列 %:、%<、%>、%:> 和 <: 分别被替换为 #、{、}、[ 和 ]。一些 IDE（如 GNU）在 GNU GCC 编译器中提供了集成的二字符处理器，而一些（如 Turbo C）则需要单独的二字符处理器。

- 33. 字符串字面量中的三字符序列

  解释：
  三字符序列即使在字符串字面量中也会被替换。字符串字面量 "Trigraph??/sequences??/in string literal" 中的三字符序列 ??/ 会被替换为字符等价项 \\。因此，三字符替换后的字符串字面量变为 "Trigraph\\sequences\\in string literal\"。打印生成的字符串时会产生上述输出。

- 34. 二字符序列：

  解释：

  向后引用：请参阅第 4 个答案中给出的解释。

  字符串字面量内的二字符序列不会被替换。

