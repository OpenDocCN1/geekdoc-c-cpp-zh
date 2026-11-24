# 60. Infinite Recursion
Infinite Recursion
Infinite Recursion
Infinite Recursion...

Caution:
Keeps on printing 'Infinite Recursion' till the run-time stack does not overflow.

# Explanation:

The given piece of code, if executed using Turbo C 3.0, keeps on printing 'Infinite Recursion' till the run-time stack does not overflow. The run-time stack overflows when a large number of activation records are stacked up and there is no memory space left for creating and stacking new activation records. Once the run-time stack overflow occurs, the program will terminate. That is why it is said that 'Infinite recursion will automatically terminate but infinite iteration will not'. Note that in Turbo C 4.5, it is not allowed to call the function main from within the function main.

# 61. Size of arr in function main is |2
Size of arr in function check is 2 (In Borland Turbo C 4.5 the output will be 4)

# Explanation:

arr declared inside the body of the function main is a two-dimensional array of integers having two rows and three columns. The parameter arr declared in the header of the function check, ptr as int arr[2][3] implicitly gets converted to int (*arr)[3], i.e. pointer to an integer array of size 3. That is why, the size occupied by arr in the function main is |2, i.e. and in the function check, ptr is 2 (as a pointer takes two bytes in Borland TC 3.0 irrespective of the data to which it points).

# 62. The result of addition is 5
The result of addition is 5

# Explanation:

The declaration statement int(*ptr)(int,int); declares ptr as a pointer to a function that accepts two integers and returns an integer. The assignment statement ptr=add assigns the starting address of the function add to the pointer ptr. The function add can be invoked by the means of pointer by either writing ptr(2,3) or (*ptr)(2,3), where 2 and 3 are the values of the arguments to the function add.

# 63. The result of called function 1 is 15
The result of called function 2 is 5
The result of called function 3 is 30
The result of called function 4 is 2

# Explanation:

The declaration statement int (*ptr[4])(int,int)={add,sub,mul,div}; declares ptr as an array of pointers to functions that accepts two integers and returns an integer. It also initializes the array locations with the starting addresses of the functions add, sub, mul and div. These functions are called in the loop by writing ptr[i](10,5), where 10 and 5 are the arguments to the functions. The functions called for the values of i: 0, 1, 2 and 3 are add, sub, mul and div, respectively. The values returned by these functions are then printed.

# 64. 5
-1

# Explanation:

The declaration fun(int(*)(int,int)); declares fun as a function that accepts a pointer to a function that accepts two integers and returns an integer. The return type of fun is not specified and by default would be int. In the function main, fun is called with add as an argument. This means that the starting address of the function add is passed as an argument to the parameter a of the function fun.