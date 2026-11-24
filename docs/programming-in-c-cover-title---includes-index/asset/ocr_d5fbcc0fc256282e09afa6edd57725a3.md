| 6. | circle_area | 5-9 | float(int) | float(*)(int) |
| 7. | swap | 5-12 | int(int*,int*) | int(*)(int*,int*) |
| 8. | sum_diff | 5-13 | void(int,int,int*) | void(*)(int,int,int*) |
| 9. | find_max_min | 5-15a | int(int[],int) | int(*)(int[],int) |
| 10. | find_max_min | 5-15b | int(int[],int) | int(*)(int[],int) |
| 11. | largest_ele | 5-16 | void(int[][10],int*,int*) | void(*)(int[][10],int*,int*) |
| 12. | f_calling_fs | 5-30 | void(int,int,int*)(int,int)) | void(*)(int,int(*)(int,int)) |

# 5.3.1.1.8.2 Assigning or Initializing a Function Pointer

A pointer to a function of type I can be assigned or initialized with the address of a function of type I or with a pointer of the same type. To assign or initialize a function pointer with the address of a function, just place the function designator (i.e. the name of the function) of a suitable and known function on the right side of the assignment operator. In the following statements, the address of the function sub is assigned to the function pointer str:

```
int sub(int,int);
int (*str)(int,int);
str=sub;
```

In the following statements, the function pointer atr is initialized with the address of the function add:

```
int add(int,int);
int(*atr)(int,int)=add;
```

The important points about the function pointer assignment or function pointer initialization are as follows:

+   1. At the time of function pointer assignment or initialization, the function designator must be known, i.e. declared or defined.

+   2. The function designator implicitly refers to the starting address of the function. However, the function designator can optionally be preceded by the address-of operator (&) to signify the address of function. The following two statements are equivalent:

```
int (*atr)(int,int)=add;
int (*atr)(int,int)=&add;
```

# 5.3.1.1.8.3 Calling a Function Using Function Pointer

A function pointer can be used to call a function in any of the following two ways:

+   1. By explicitly dereferencing it using the dereference operator, i.e. *

+   2. By using its name instead of the function's name

Program 5-27 illustrates the method of calling a function using the function pointers.