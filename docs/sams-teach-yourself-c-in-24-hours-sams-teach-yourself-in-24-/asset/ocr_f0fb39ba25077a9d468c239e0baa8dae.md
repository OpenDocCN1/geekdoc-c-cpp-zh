# Understanding Function Headers and Prototypes

The swap() function that takes references is easier to use and the code is easier to read. But how does the calling function know if the values are passed by reference or by value? As a user of swap(), the programmer must ensure that swap() will in fact change the parameters.

This is another use for the function prototype. By examining the parameters declared in the prototype, which is typically in a header file along with all the other prototypes, the programmer knows that the values passed into swap() are passed by reference and thus will be swapped properly.

If swap() had been a member function of a class, the class declaration, also available in a header file, would have supplied this information.

In C++, users of classes (any other class's function using the class) rely on the header file to tell all that is needed; it acts as the interface to the class or function. The actual implementation is hidden from the client. This enables the programmer to focus on the problem at hand and to use the class or function without concern for how it is implemented.

# Returning Multiple Values

As discussed, functions can return only one value. What if you need to get two values back from a function? One way to solve this problem is to pass two objects into the function by reference. The function then can fill the objects with the correct values. Because passing by reference enables a function to change the original objects, this effectively lets the function return two pieces of information. This approach bypasses the return value of the function, which then can be reserved for reporting errors.

Once again, this can be done with references or pointers. The ReturnPointer program in Listing 12.7 demonstrates a function that returns three values, two as pointer parameters and one as the return value of the function.

```
LISTING 12.7 The Full Text of ReturnPointer.cpp
1: #include <lostream>
2:
3: short factor(int, int*, int*);
4:
5: int main()
6: {
7: int number, squared, cubed;
```