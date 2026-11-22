```
void swap(int a, int b);
```

In the preceding code snippet, when the `swap()` function is called, it creates a new variables a and b of int datatype and then assigns the values 5 and 7 to the a and b variables respectively.

Listing 37 shows how to invoke a function by using call by value ( you can find the Func9.cpp file on the CD in the code/chapter 2 folder):

# ▶ Listing 37: Demonstrating the Call by Value

```
#include <iostream.h>

int main()
{
    void swap(int, int);
    int num1=40, num2 = 60;

    cout<<"Main: Before Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    swap(num1, num2);

    cout<<"Main: After Swap num1 = "<<num1<<" and num2 = "<<num2<<endl;
    return 0;
}
void swap(int a, int b)
{
    cout<<"Swap: Before Swap a = "<<a<<" and b = "<<b<<endl;
    int c;
    c = a;
    a = b;
    b = c;
    cout<<"Swap: After Swap a = "<<a<<" and b = "<<b<<endl;
}
```

Output:

```
Main: Before Swap num1 = 40 and num2 = 60
Swap: Before Swap a = 40 and b = 60
Swap: After Swap a = 60 and b = 40
Main: After Swap num1 = 40 and num2 = 60
```

In Listing 37, the value of `num1` and `num2` variables, after execution of the `swap()` function, remains unchanged because when the `swap()` function is called, the copy of `num1` and `num2` are passed to the variables, a and b. The changes that are made to the values of a and b variables inside the `swap()` function are actually made to the copy of `num1` and `num2` variables. No changes have been made to the actual `num1` and `num2` variables. Therefore, after calling the `swap()` function, the value of `num1` and `num2` remains unchanged.

The second technique of passing argument to a function is call by reference. In this technique, you can pass arguments to a function in two ways: using pointers and using references. In both ways, the actual original object is passed into the function, and not a copy is created within the scope of the function. When you pass arguments to a function using pointer, you use the `*` operator; while using a reference, you use the `&` operator. Using the `&` operator, the