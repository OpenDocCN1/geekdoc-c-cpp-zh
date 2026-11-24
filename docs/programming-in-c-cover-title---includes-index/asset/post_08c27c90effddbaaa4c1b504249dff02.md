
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

## Multiple-choice Questions

- 81. The difference between variable declaration and variable definition is that
  - a. Declaration allocates memory for a variable while definition does not
  - b. Variable can be defined many times but can be declared only once
  - c. Definition allocates memory for a variable while declaration does not
  - d. None of these

- 82. The region of the program in which an identifier will be visible is determined on the basis of
  - a. Scope of the identifier
  - b. Lifetime of the identifier
  - c. Storage class of the identifier
  - d. None of these

- 83. The region of the program in which the storage for an identifier is guaranteed to be reserved is determined on the basis of
  - a. Scope of the identifier
  - b. Lifetime of the identifier
  - c. Storage class of the identifier
  - d. None of these

- 84. The identifier declared outside of all the functions and their parameter lists have
  - a. Global scope
  - b. Local scope
  - c. Function scope
  - d. Function prototype scope

- 85. The statement int a;
  - a. Defines an identifier a
  - b. Declares an identifier a
  - c. Neither defines nor declares an identifier a. It is erroneous
  - d. None of these

- 86. The statement extern int a;
  - a. Is a definition of identifier a
  - b. Is a declaration of identifier a
  - c. Is both a declaration as well as a definition of identifier a
  - d. None of these

- 87. The statement extern int a=200, if present in global scope
  - a. Defines an identifier a
  - b. Declares identifier a
  - c. It is erroneous to initialize extern variable in global scope
  - d. None of these

- 88. The statement extern int a=200, if present in local scope
  - a. Defines an identifier a
  - b. Declares identifier a
  - c. It is erroneous to initialize extern variable in local scope
  - d. None of these

- 89. The ideal relationship between the scope and the lifetime of an identifier is that
  - a. Scope of an identifier should be a subset of lifetime of an identifier
  - b. Lifetime of an identifier should be a subset of scope of an identifier
  - c. Scope of an identifier should be the same as the lifetime of an identifier
  - d. None of these

- 90. The lifetime of global variables by default is
  - a. Static
  - b. Automatic
  - c. Allocated
  - d. None of these
