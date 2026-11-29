# Memory Sharing

Pointers can improve program efficiency by allowing memory blocks to be shared. For example, when we call a function, we can pass a pointer to a block of memory instead of passing a copy of the block using reference parameters. You've most likely seen these before; they are parameters in which an ampersand (&) appears between the type and the name in the formal parameter list:

```
void refParamFunction (int &x) {
    *x = 10;
}

int number = 5;
refParamFunction(&number);
cout << number << "\n";
```

**NOTE** The spaces shown before and after the ampersand symbol are not required—I just include them here for aesthetic reasons. In other developers' code, you may see `int& x`, `int &x`, or perhaps even `int&x`.

In this code, the formal parameter x is not a copy of the argument number ①, rather, it is a reference to the memory where number is stored. Therefore, when x is changed ②, the memory space for number is changed, and the output at the end of the code snippet is 10. Reference parameters can be used as a mechanism to send values out of a function, as shown in this example. More broadly, reference parameters allow the called function and the calling function to share the same memory, thus lowering overhead. If a variable being passed as a parameter occupies a kilobyte of memory, passing the variable as a reference means copying a 32- or 64-bit pointer instead of the kilobyte. We can signal that we are using a reference parameter for performance, not its output, by using the const keyword:

```
int anotherFunction(const int & x);
```

By prefixing the word const in the declaration of the reference parameter x, anotherFunction will receive a reference to the argument passed in the call but will be unable to modify the value in that argument, just like any other const parameter.

In general, we can use pointers in this way to allow different parts of a program, or different data structures within the program, to have access to the same data without the overhead of copying.

# When to Use Pointers

As we discussed with arrays, pointers have potential drawbacks and should be used only when appropriate. How do we know when pointer use is appropriate? Having just listed the benefits of pointers, we can say that pointers should be used only when we require one or more of their benefits. If your program needs a structure to hold an aggregate of data, but you can't accurately estimate