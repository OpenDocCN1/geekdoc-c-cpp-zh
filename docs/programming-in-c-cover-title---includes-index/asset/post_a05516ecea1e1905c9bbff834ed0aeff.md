
```c
37. main()
{
int a=0,b=20,c;
c=add(a,b);
printf("The result after addition is %d",c);
}
int add(int a, int b)
{
return a+b;
}
```

```c
38. main()
{
int add(int,int)a,b;
a=b=0;
printf("The result of addition is %d",add(a,b));
}
int add(int a,int b)
{
return a+b;
}
```

```c
39. int add(int,int);
main()
{
int a=0,b=0,c;
c=add(a,b);
printf("The result after addition is %d",c);
}
int add(int a,int b)
{
return a+b;
}
```

```c
40. main()
{
int add(int,int)a,b,c;
a=10,b=20;
c=add(a,b);
printf("The result of addition is %d",add(a,b));
}
int add(int a,b)
{
return a+b;
}
```

```c
41. main()
{
int add(int,int)a,b,c;
a=10,b=20;
c=add(a,b);
printf("The result of addition is %d",c);
int add(int a,int b)
{
    return a+b;
}
}
```

```c
42. void fun(int a)
{
    printf("The value of a inside fun is %d\n",a);
}
main()
{
    int a=10,b;
    b=fun(a);
    printf("The value of b after call to fun is %d",b);
}
```

```c
43. fun(int a)
{
    printf("The value of a inside fun is %d",a);
}
main()
{
    int a=10,b;
    b=fun(a);
    printf("\nThe value of b after call to fun is %d",b);
}
```

```c
44. fun(int a)
{
    printf("The value of a inside fun is %d\n",a);
    a+=2;
}
main()
{
    int a=10,b;
    b=fun(a);
    printf("The value of b after call to fun is %d",b);
}
```

```c
45. int add(int,int);
main()
{
    int a=10,b=20,c;
    c=add(a,b);
    printf("The result after addition is %d",c);
}
int add(int a, int b)
{
    a+b;
}
```

```c
46. int add(int,int);
main()
{
    int a=10,b=20;
    c=add(a,b);
    printf("The result after addition is %d",c);
}
int add(int a, int b)
{
    a+b;
    return;
}
```

```c
47. int add(int a, int b)
{
 return a+b;
 }
main()
{
 int c;
 c=add(0);
 printf("The result after addition is %d",c);
 }
```

```c
48. int add(int a, int b=12)
{
 return a+b;
 }
main()
{
 int c;
 c=add(0);
 printf("The result after addition is %d",c);
 }
```

```c
49. int add(int a, int b=12)
{
 return a+b;
 }
main()
{
 int c;
 c=add(0,20);
 printf("The result after addition is %d",c);
 }
```

```c
50. int add(int a=12,int b)
{
 return a+b;
 }
main()
{
 int c;
 c=add(10,20);
 printf("The result after addition is %d",c);
 }
```

```c
51. int swap(int a, int b)
{
    a^=b^=a^=b;
    printf("The values of a and b in swap are %d %d\n",a,b);
}
main()
{
    int a=10,b=20;
    printf("This is illustration of pass by value\n");
    printf("The values of a and b before swap are %d %d\n",a,b);
    swap(a,b);
    printf("The values of a and b after swap are %d %d\n",a,b);
}
```

```c
52. int swap(int *a, int *b)
{
    *a^=*b^=*a^=*b;
    printf("The values of a and b in swap are %d %d\n",*a,*b);
}
main()
{
    int a=10,b=20;
    printf("This is illustration of pass by reference or address\n");
    printf("The values of a and b before swap are %d %d\n",a,b);
    swap(&a,&b);
    printf("The values of a and b after swap are %d %d\n",a,b);
}
```

```c
53. int sum_diff(int a, int b)
{
    int sum=a+b;
    int diff=a-b;
    return sum,diff;
}
main()
{
    int a=20,b=10;
    printf("Sum is %d and Difference is %d\n",sum_diff(a,b),sum_diff(a,b));
}
```

```c
54. int sum_diff(int a, int b)
{
    int sum=a+b;
    int diff=a-b;
    return sum, return diff;
}
main()
{
    int a=20,b=10;
    printf("Sum is %d and Difference is %d\n",sum_diff(a,b),sum_diff(a,b));
}
```

```c
55. int sum_diff(int a,int b)
{
 int sum=a+b;
 int diff=a-b;
 return sum;
 return diff;
}
main()
{
 int a=20,b=10;
 printf("Sum is %d and Difference is %d\n",sum_diff(a,b),sum_diff(a,b));
}
```

```c
56. sum_diff(int a,int b,int *sum,int *diff)
{
 *sum=a+b;
 *diff=a-b;
}
main()
{
 int a=20,b=10,sum,diff;
 sum_diff(a,b,&sum,&diff);
 printf("Sum is %d and Difference is %d\n",sum,diff);
}
```

```c
57. fun()
{
 return printf("Control is in Function\n");
}
fun2()
{
 return printf("Control is in Function2\n");
}
main()
{
 printf("%d %d",fun(),fun2());
}
```

```c
58. fun()
{
 return printf("Control is in Function\n");
}
fun2()
{
 return printf("Control is in Function2\n");
}
main()
{
 printf("%d %d",fun()+fun2());
}
```

```c
59. int fact(int no)
{
    if(no==1)
        return 1;
    else
        return no*fact(no-1);
}
main()
{
    int temp;
    temp=fact(4);
    printf("The value of factorial of 4 is %d", temp);
}
```

```c
60. main()
{
    printf("Infinite Recursion\n");
    main();
}
```

```c
61. check_ptr(int [2][3]);
main()
{
    int arr[2][3]={{1,2,3,4,5,6}};
    printf("Size of arr in function main is %d\n",sizeof(arr));
    check_ptr(arr);
}
check_ptr(int arr[2][3])
{
    printf("Size of arr in function check is %d",sizeof(arr));
}
```

```c
62. int add(int a,int b)
{
    return a+b;
}
main()
{
    int (*ptr)(int,int);
    ptr=add;
    printf("The result of addition is %d\n",ptr(2,3));
    printf("The result of addition is %d",(*ptr)(2,3));
}
```

```c
63. int add(int a,int b)
{
    return a+b;
}
int sub(int a,int b)
{
    return a-b;
}
int mul(int a,int b)
{
    return a*b;
}
int div(int a,int b)
{
    return a/b;
}
main()
{
    int (*ptr[4])(int,int)={add,sub,mul,div};
    int i;
    for(i=0;i<4;i++)
        printf("The result of called function %d is %d\n",i+1,ptr[i](10,5));
}
```

```c
64. int add(int,int);
    int sub(int,int);
    fun(int(*)(int,int));
    main()
    {
        printf("%d%d\n",fun(add));
        printf("%d%d",fun(sub));
    }
    fun(int (*a)(int,int))
    {
        return a(2,3);
    }
    int add(int a,int b)
    {
        return a+b;
    }
    int sub(int a,int b)
    {
        return a-b;
    }
```

```c
65. int add(int a,int b){return a+b;}
    int sub(int a,int b){return a-b;}
    int mult(int a,int b){return a*b;}
    int dv(int a,int b){return a/b;}
    int (*f_returning_fps(int,int))(int,int);
    main()
    {
        int i=1,j=3,res1,res2;
        res1=f_returning_fps(i)(15,5);
        printf("Result of operation is %d\n",res1);
        res2=f_returning_fps(j)(15,5);
        printf("Result of operation2 is %d\n",res2);
    }
    int(*f_returning_fps(int a))(int,int)
    {
        int (*arr[4])(int,int)=(add,sub,mult,dv);
        return arr[a];
    }
```

## Multiple-choice Questions

- 66. A function can return
  - a. No value
  - b. Only one value
  - c. Two values
  - d. As many values as the user likes

- 67. By default, the return type of a function is
  - a. char
  - b. int
  - c. float
  - d. void

- 68. A function can be
  - a. Defined within another function
  - b. Declared within another function
  - c. Both defined as well as declared within another function
  - d. None of these

- 69. Which of the following can be a possible return type of a function?
  - a. Array type
  - b. Function type
  - c. Pointer type
  - d. All of these

- 70. Which of the following is not a valid parameter type for a function?
  - a. Array type
  - b. Function type
  - c. Pointer type
  - d. None of these

- 71. A function that calls itself within its own body is called
  - a. Mutually recursive
  - b. Indirect recursive
  - c. Direct recursive
  - d. None of these

- 72. The changes made in the parameters in the called function are reflected to the calling function. The probable method of argument passing is:
  - a. Pass by value
  - b. Pass by reference
  - c. Any of pass by value or pass by reference
  - d. None of these

- 73. The method used to pass an array to a function is
  - a. Value
  - b. Reference
  - c. Cannot be passed to functions
  - d. None of these

- 74. Which of the following is a definite advantage of recursion over iteration?
  - a. Better execution speed
  - b. Saving in memory space
  - c. Ease of expression
  - d. None of these

- 75. The declaration statement int *(*ptr)(int, int); declares ptr to be
  - a. Pointer to a function that accepts two integers and returns an integer
  - b. A function that accepts two integers and returns a pointer to an integer
  - c. Pointer to an array of two integers
  - d. None of these

- 76. The execution of a program
  - a. Always starts with main function
  - b. Starts with the function that is defined first
  - c. Can start from any function
  - d. None of these

- 77. The type of a function depends upon
  - a. Its return type
  - b. Types of its parameters
  - c. Its return type and types of its parameters
  - d. None of these

- 78. The values given to a function at the time of making the function call are called
  - a. Actual arguments
  - b. Formal arguments
  - c. Formal parameters
  - d. None of these

- 79. The statement that is used to terminate the execution of a function is
  - a. break statement
  - b. return statement
  - c. continue statement
  - d. exit function call statement

- 80. main is a
  - a. User-defined function
  - b. Library function
  - c. Pre-defined function
  - d. None of these

- 81. In the C statement, scanf("%f",&a); the order in which functions f1, f2 and f3 are called is
  - a. f1, f2, f3
  - b. f2, f3, f1
  - c. f3, f2, f1
  - d. Random order

- 82. In the C statement, scanf("%f",&a); the order in which functions f1, f2 and f3 are called is
  - a. f1, f2, f3
  - b. f2, f3, f1
  - c. f3, f2, f1
  - d. Random order

- 83. In the C statement, printf("%d %d %d ",f1(2),f2(3),f3(4)); the order in which functions f1, f2 and f3 are called is
  - a. f1, f2, f3
  - b. f3, f2, f1
  - c. Random order
  - d. The order is unspecified and is compiler dependent

- 84. The number of times Infinite recursion is printed by the following C program is

```c
main()
{
    printf("Infinite recursion\n");
    main();
}
```

  - a. Infinite number of times
  - b. 32767 times
  - c. Till the run-time stack does not overflow
  - d. 65535 times

- 85. Which of the following is a variable argument function?
  - a. printf
  - b. puts
  - c. gets
  - d. strcpy
