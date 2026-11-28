```
7:  int *pointer2 = nullptr;
8: 
9:  // give pointer the address of value2
10: pointer2 = &value2;
11: // dereference the pointer and assign to value1
12: value1 = *pointer2;
13: pointer2 = 0;
14: 
15: std::cout << "value1 = " << value1 << "\n";
16: 
17: return 0;
18: }
```

Run Swapper to produce the following output:

value1 = 1700

The pointer2 variable is initialized as a null pointer, then assigned the address of the value2 variable on line 10. This is dereferenced and stored in value1 (line 12), replacing its original value.

> Your compiler might fail with an error message such as “nullptr” was not declared in this scope.” This error indicates that your C++ development environment does not support the C++0x features described during this hour—or that you’re not compiling with these features turned on. The GNU Compiler Collection version 4.6.0 supports C++0x, as long as you compile with the command-line option -std=c++0x.
> 
> Even if your compiler doesn’t support these features, they should be simple enough to learn even without hands-on experience trying them out.

# Compile-Time Constant Expressions

C++ compilers do everything they can to make programs run faster, optimizing the code that you’ve written wherever possible. One simple opportunity for increased efficiency is when two constants are added together, as in this sample code:

```
const int decade = 10;
int year = 2011 + decade;
```

Because both halves of the expression 2011 + decade are constants, compilers evaluate the expression and store it in compiled form as the result 2021. The compiler acts as if year were assigned the value 2021.