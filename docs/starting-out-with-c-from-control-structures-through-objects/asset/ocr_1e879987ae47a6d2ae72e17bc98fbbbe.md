# Program 9-3 (continued)

# Program Output

```
Here is the value in x, printed twice:
25
25
Once again, here is the value in x:
100
100
```

Take a closer look at the statement in line 10:

```
ptr = &x;
```

This statement assigns the address of the x variable to the ptr variable. Now look at line 15:

```
cout << *ptr << endl; // Displays the contents of x
```

When you apply the indirection operator (*) to a pointer variable, you are working, not with the pointer variable itself, but with the item it points to. Because this statement sends the expression *ptr to the cout object, it does not display the value in ptr, but the value that ptr points to. Since ptr points to the x variable, this statement displays the contents of the x variable.

Suppose the statement did not use the indirection operator. Suppose that statement had been written as:

```
cout << ptr << endl; // Displays an address
```

Because the indirection operator is not applied to ptr in this statement, it works directly with the ptr variable. This statement would display the address that is stored in ptr.

Now take a look at the following statement, which appears in line 19:

```
*ptr = 100;
```

Notice the indirection operator being used with ptr. That means the statement is not affecting ptr, but the item that ptr points to. This statement assigns 100 to the item ptr points to, which is the x variable. After this statement executes, 100 will be stored in the x variable.

Program 9-4 demonstrates that pointers can point to different variables.

# Program 9-4

```
1 // This program demonstrates a pointer variable referencing
2 // different variables.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 int x = 25, y = 50, z = 75; // Three int variables
9 int *ptr; // Pointer variable
10
```