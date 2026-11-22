
## TWO TRUTHS AND A LIE: AN INTRODUCTION TO THE string CLASS

- 1. The string class simplifies string handling compared to using character arrays.
- 2. A disadvantage to using the string class is that errors occur when you assign a long value to a string that previously held a shorter value.
- 3. It is a reasonable option to choose never to bother with character arrays for storing string values and to always use the string class instead.

The statement #2 is "When you use the string class memory locations are assigned as needed for values."

## USING POINTERS

You can access the value of any variable by using the variable's name. In contrast, inserting an ampersand in front of the variable's name allows you to access its address.

You also can declare variables that can hold memory addresses. These variables are called **pointer variables**, or simply **pointers**. You declare a pointer with a type, just like other variables. A pointer's type indicates the type of variable that has an address the pointer can hold. To indicate that a variable is a pointer, you use an asterisk following the data type. For example, `int * aPointer;` declares an integer pointer variable named `aPointer`. The `aPointer` variable can hold the address of any integer variable. For example, if you declare `int myValue;`, then you can make the assignment, `aPointer = &myValue;`. You then can output the contents of `myValue` in one of two ways:

```
cout << myValue;
or
cout << *aPointer;
```

> Pointers do not contain data; they contain a reference to data.

> Whitespace surrounding it does not matter, so each of the following statements declares an integer pointer:
>
> ```
> int *aPointer;
> int *aPointer;
> int *aPointer;
> int * aPointer;
> ```

> The asterisk has a different meaning when it is used in a binary operator. In this case, it means that in C++, the asterisk is polymorphic.

The statement `cout << myValue;` tells the program to display the value stored at the memory location `myValue`. The statement `cout << *aPointer;` tells the program to display the value stored at the address held in `aPointer`. Because the address held in `aPointer` is the address of `myValue`, the output from both statements is the same. You interpret `*aPointer` as "the contents at the address pointed to by `aPointer`," or more simply, as "the contents at `aPointer`." When used with a pointer, the asterisk is the **dereference operator**. It is a unary operator; it returns the value of the pointer that follows it.

## CHAPTER FIVE

You can output the memory address of myValue in one of two ways:

```
cout << &myValue;
```

or

```
cout << &aPointer;
```

You read the first statement as "Output the address of the variable myValue", you read the second as "Output the value of &aPointer", which currently is the address of the myValue variable." Of course, you don't frequently have a reason to output a variable's memory address, but in C++, you can.

The major difference between using a pointer name and the address operator with a variable name is that a variable's address is a constant, but a pointer is a variable. That is, a variable's address is fixed permanently when you compile a program, but with a pointer variable, you can assign the address of any variable of the same type to the pointer, and you also can change the address stored in the pointer as many times as you want. For example, if you declare three integers named x, y, and z, and an integer pointer named aPointer, then you can make any or all of the following statements:

```
aPointer = &x;
aPointer = &y;
aPointer = &z;
```

The address of a variable, such as &myValue, is a constant. You cannot assign any other value to the address of the myValue variable; its address is fixed and unalterable at the time you compile the program.

> A pointer variable can be an lvalue. That is, a pointer variable can be on the left side of an assignment statement. You first learn about lvalues in Chapter 1.

## TWO TRUTHS AND A LIE: USING POINTERS

- 1. Pointers hold memory addresses.
- 2. The asterisk is the reference operator.
- 3. A variable's address is a constant, but a pointer is a variable.

## USING A POINTER INSTEAD OF AN ARRAY NAME

Advanced C++ programmers use pointers for many purposes. Sometimes they use a pointer as an alternative to an array name. Remember that any array name is actually a memory address, and that pointers hold memory addresses. Therefore, a pointer can also hold an array name, as long as the pointer type and array type are the same.

The program illustrated in Figure 5-44 shows five different ways to access the same seven values. The program declares an integer array with sales figures for seven days for a small business. The program also declares an integer pointer and assigns the address of the first sales figure to that pointer. Then the program displays the same sales figures using five different methods. The five lines of output, all identical, are shown in Figure 5-45.

```
#include <iostream>
using namespace std;
int main()
{
    const int DAYS = 7;
    int sales[DAYS] = {500, 300, 450, 200, 525, 800, 1000};
    int *p = sales;
    // would produce identical results
    int x;
    for(x = 0; x < DAYS; ++x)
        cout << *p++ << " ";
    cout << endl;
    for(x = 0; x < DAYS; ++x)
        cout << *sales << " ";
    cout << endl;
    for(x = 0; x < DAYS; ++x)
        cout << *(sales + x) << " ";
    cout << endl;
    for(x = 0; x < DAYS; ++x)
        cout << *(p + x) << " ";
    cout << endl;
    for(x = 0; x < DAYS; ++x)
        cout << *p << " ";
    cout << endl;
    return 0;
}
```

Figure 5-44 Program that uses both array and pointer notation

![](img/931ae0131a3043a96531f0f62c6ccd8c_225_0.png)

Figure 5-45 Output of the program in Figure 5-44

The first loop shown in Figure 5-44 shows traditional array and subscript notation:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << sales[x] << " ";
```

The array name (sales) is used with a subscript, x, that takes on the sequence of values from 0 through 6. Each of the seven sales figures is output, preceded by a dollar sign and followed by two spaces.

The second loop in the program shows that the pointer variable p can be used in exactly the same manner as the array name sales:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << p[x] << " ";
```

The array name sales is a memory address, or constant pointer, and p is a variable pointer that has been initialized to the beginning of the sales array. Both sales and p hold the same memory address, and either can be used with square brackets and a subscript that indicates which value following the memory address should be accessed. In other words, the subscript simply indicates how far away a value is from the starting address of the array.

The third loop shown in the program in Figure 5-44 is written using more complicated syntax:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << *(sales + x) << " ";
```

Although subscript notation is generally easier to understand, the third loop illustrates that if you access the contents (represented by the asterisk) of the address at sales (the beginning address of the array) plus x more integers (either 0, 1, 2, or so on), the result is that you access each succeeding value in the array.

The array name sales is a constant address therefore you cannot alter it with a statement such as ++sales (just as you cannot alter a numeric constant with a statement such as +9). However, you can refer to the location sales + 1 as this statement does not attempt to alter sales.

The fourth loop is similar to the third one:

```
for(x = 0; x < DAYS; ++x)
    cout << " $" << *(p + x) << " ";
```

This loop displays the contents at the memory address p + 0. Then the contents at the memory address p + 1, and so on. The calculated address p + 0 is the same as the beginning address of the array. The address p + 1 is the same as the address one integer away from the beginning of the array, also known as sales[1], and in this case, also known as sales[1].
