

- 40.
  ```c
  {
      lab:
      printf("Labels have function scope");
  }
  main()
  {
      goto lab;
  }
  ```

- 41.
  ```c
  int var=100;
  main()
  {
      extern int var;
      extern int var;
      printf("The value of var is %d",var);
  }
  ```

- 42.
  ```c
  int var=200;
  int var=250;
  main()
  {
      printf("Multiple definitions");
  }
  ```

- 43.
  ```c
  auto int var=200;
  main()
  {
      printf("The value of var is %d",var);
  }
  ```

- 44.
  ```c
  main()
  {
      int exp=i=j=0;
      switch(exp)
      {
          case 1:
          {
              int j=2;
              printf("The value of j in case 1 is %d\n",j);
          }
          case 2:
          {
              printf("The value of j in case 2 is %d\n",j);
          }
      }
  }
  ```

- 45.
  ```c
  main()
  {
      extern int var;
      printf("The value of var is %d",var);
  }
  ```

- 46.
  ```c
  main()
  {
      extern int var;
      printf("The value of var is %d",var);
  }
  int var=200;
  ```

- 47.
  ```c
  main()
  {
      extern int var;
      printf("The value of var is %d",var);
      int var=200;
  }
  ```

- 48.
  ```c
  extern int var=200;
  main()
  {
      printf("The value of var is %d",var);
  }
  ```

- 49.
  ```c
  main()
  {
      extern int var=200;
      printf("The value of var is %d",var);
  }
  ```

- 50.
  ```c
  function(static int para)
  {
      printf("The value of parameter is %d",para);
  }
  main()
  {
      int var=200;
      printf("The value of var is %d",var);
      function(var);
  }
  ```

- 51.
  ```c
  int var;
  main()
  {
      printf("If not initialized, the value of global variable will be %d",var);
  }
  ```

- 52.
  ```c
  main()
  {
      int var;
      printf("If not initialized, the value of local variable will be %d",var);
  }
  ```

- 53.
  ```c
  main()
  {
      static int var;
      printf("If not initialized, the value of static local variable will be %d",var);
  }
  ```

- 
  ```c
  main()
  {
      static extern int var;
      printf("The value of var is %d\n",var);
  }
  ```

- 
  ```c
  int a=200;
  main()
  {
      int b=300;
      printf("The values in outer block of main are %d %d\n",a,b); // line 1
      {
          int a=400;
          printf("The values in inner block of main are %d %d\n",a,b); // line 2
      }
      printf("The values back in outer block of main are %d %d\n",a,b); // line 3
  }
  ```

| one.c | two.c |
| :--- | :--- |
| extern_function();
main()
{
    extern int var;
    printf("The value of external var is %d\n",var);
    extern_function();
} | int var=200;
extern_function()
{
    printf("Function in other translation unit");
} |

| one.c | two.c |
| :--- | :--- |
| static_function();
main()
{
    extern int var;
    printf("The value of external var is %d\n",var);
    static_function();
} | static int var=200;
static static_function()
{
    printf("Function in other translation unit");
} |

| one.c | two.c |
| :--- | :--- |
| int var=200;
function()
{
    printf("Function in same translation unit");
}
main()
{
    printf("The value of external var is %d\n",var);
    function();
} | int var=200;
function()
{
    printf("Function in other translation unit");
} |

- 
  ```c
  fib_term()
  {
      int a=0,b=1;
      int c;
      c=a+b; b=b=c;
      return c;
  }
  main()
  {
      int count=0;
      printf("First five terms of Fibonacci series are.\n");
      for(n=0;n<=5;++n)
      printf("%d ",fib_term());
  }
  ```

- 60.
  ```c
  fib_term()
  {
      static int a=0,b=1;
      int c;
      c=a+b; a=b; b=c;
      return c;
  }
  main()
  {
      int count=0;
      printf("First five terms of Fibonacci series are.\n");
      for(n=0;n<=5;++n)
      printf("%d ",fib_term());
  }
  ```

- 61.
  ```c
  main()
  {
      int i=5;
      printf("The value of i is %d\n",i--);
      if(i)
      main();
  }
  ```

- 62.
  ```c
  main()
  {
      static int i=5;
      printf("The value of i is %d\n",i--);
      if(i)
      main();
  }
  ```

- 63.
  ```c
  main()
  {
      int i;
      for(i=0; i<3; i++)
      {
          int x = 0;
          static int y = 0;
          printf("x=%d y=%d\n",x++, y++);
      }
  }
  ```

- 64.
  ```c
  int *j;
  func()
  {
      static int i=0;
      j=&i;
  }
  main()
  {
      func();
      printf("The value of i in function func is %d",*j);
  }
  ```

- 65.
  ```c
  main()
  {
      int *j;
      {
          int i=0;
          j=&i;
      }
      printf("The value of i is %d",*j);
  }
  ```

- 66.
  ```c
  main()
  {
      int* ptr;
      ptr=malloc(sizeof(int));
      *ptr=200;
      printf("The value of allocated object is %d",*ptr);
  }
  ```

- 67.
  ```c
  main()
  {
      int* ptr;
      ptr=(int*)malloc(sizeof(int));
      *ptr=200;
      printf("The value of allocated object is %d",*ptr);
  }
  ```

- 68.
  ```c
  main()
  {
      int* ptr;
      ptr=(int*)malloc(sizeof(int));
      printf("If it's not assigned a value, the allocated object has %d",*ptr);
  }
  ```

- 69.
  ```c
  main()
  {
      int* ptr;
      ptr=(int*)calloc(1,sizeof(int));
      printf("If it's not assigned a value, the allocated object has %d",*ptr);
  }
  ```

- 70.
  ```c
  main()
  {
      int *ptr;
      ptr=(int*)malloc(256*256L);
      if(ptr==NULL)
      printf("Memory allocation fails");
      else
      printf("Memory allocation successful");
  }
  ```

- 71.
  ```c
  main()
  {
      int *ptr;
      ptr=(int*)malloc(256*256L-1);
      if(ptr==NULL)
      printf("Memory allocation fails");
      else
      printf("Memory allocation successful");
  }
  ```

- 72.
  ```c
  main()
  {
      int *ptr;
      ptr=(int*)malloc(256*256L);
      if(ptr==NULL)
      printf("Memory allocation fails");
      else
      printf("Memory allocation successful");
  }
  ```

- 73.
  ```c
  main()
  {
      char *ptr;
      ptr=(char*)malloc(6);
      strcpy(ptr,"Hello");
      puts(ptr);
      strcat(ptr,"Readers!!");
      puts(ptr);
  }
  ```

- 74.
  ```c
  main()
  {
      char *ptr;
      ptr=(char*)malloc(6);
      strcpy(ptr,"Hello");
      puts(ptr);
      ptr=(char*)realloc(ptr,15);
      strcat(ptr,"Readers!!");
      puts(ptr);
  }
  ```

- 75.
  ```c
  main()
  {
      typedef int i;
      i var=200;
      printf("The value of variable var is %d",var);
  }
  ```

- 76.
  ```c
  main()
  {
      typedef static int i;
      i var=200;
      printf("The value of variable var is %d",var);
  }
  ```

- 77.
  ```c
  main()
  {
      typedef char* cp;
      cp i;
      printf("The size of i and j is %d %d",sizeof(i),sizeof(j));
  }
  ```

- 78.
  ```c
  char * print_string()
  {
      char str[]="Strings!!";
      puts(str);
      return str;
  }
  main()
  {
      puts(print_string());
  }
  ```

- 79.
  ```c
  char * print_string()
  {
      static char str[]="Strings!!";
      puts(str);
      return str;
  }
  main()
  {
      puts(print_string());
  }
  ```

- 80.
  ```c
  char * print_string()
  {
      char *str="Strings!!";
      puts(str);
      return str;
  }
  main()
  {
      puts(print_string());
  }
  ```

## 选择题

- 81. 变量声明与变量定义的区别在于
  - a. 声明为变量分配内存，而定义不分配
  - b. 变量可以定义多次，但只能声明一次
  - c. 定义为变量分配内存，而声明不分配
  - d. 以上都不是

- 82. 标识符在程序中可见的区域由以下内容决定
  - a. 标识符的作用域
  - b. 标识符的生存期
  - c. 标识符的存储类
  - d. 以上都不是

- 83. 保证为标识符保留存储空间的程序区域由以下内容决定
  - a. 标识符的作用域
  - b. 标识符的生存期
  - c. 标识符的存储类
  - d. 以上都不是

- 84. 在所有函数及其参数列表之外声明的标识符具有
  - a. 全局作用域
  - b. 局部作用域
  - c. 函数作用域
  - d. 函数原型作用域

- 85. 语句 int a;
  - a. 定义标识符 a
  - b. 声明标识符 a
  - c. 既不定义也不声明标识符 a。这是错误的
  - d. 以上都不是

- 86. 语句 extern int a;
  - a. 是标识符 a 的定义
  - b. 是标识符 a 的声明
  - c. 既是标识符 a 的声明，也是定义
  - d. 以上都不是

- 87. 语句 extern int a=200，如果存在于全局作用域中
  - a. 定义标识符 a
  - b. 声明标识符 a
  - c. 在全局作用域中初始化 extern 变量是错误的
  - d. 以上都不是

- 88. 语句 extern int a=200，如果存在于局部作用域中
  - a. 定义标识符 a
  - b. 声明标识符 a
  - c. 在局部作用域中初始化 extern 变量是错误的
  - d. 以上都不是

- 89. 标识符的作用域与生存期之间的理想关系是
  - a. 标识符的作用域应为其生存期的子集
  - b. 标识符的生存期应为其作用域的子集
  - c. 标识符的作用域应与其生存期相同
  - d. 以上都不是

- 90. 全局变量默认的生存期是
  - a. 静态
  - b. 自动
  - c. 已分配
  - d. 以上都不是

