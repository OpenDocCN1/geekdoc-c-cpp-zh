
access modifiers. You can avoid `dynamic_cast` if your inheritance hierarchy is well designed and you invoke virtual functions using the base class instance. Thus, many experts hold the view that well-programmed, modern C++ applications can do without casting operators. These operators are necessary, however, when addressing interoperability issues with legacy code.

| DO | DON'T |
| :--- | :--- |
| **DO** remember that casting a `Derived*` to a `Base*` is called upcasting and is inherently safe. | **DON'T** forget to check a pointer for validity after using `dynamic_cast`. |
| **DO** remember that casting a `Base*` directly to a `Derived*` is called downcasting, and it can be unsafe unless you use `dynamic_cast` and check for success. | **DON'T** design an application around RTTI using `dynamic_cast`; use well-implemented virtual functions instead. |
| **DO** remember that the objective of creating an inheritance hierarchy is typically to have virtual functions that, when invoked, use base class pointers to ensure that the available derived class versions are invoked. | |

## Summary

In this lesson, you learned the different C++ casting operators, as well as the arguments for and against using them. You also learned that, in general, you should avoid the use of casts.

## Q&A

Q. Is it okay to modify the contents of a `const` object by casting a pointer or reference to it using `const_cast`?

A. Most definitely not. The result of such an operation is not defined and is certainly not desired.

Q. I need a `Bird*` but have a `Dog*` at hand. The compiler does not allow me to use the pointer to the `Dog` object as a `Bird*`. However, when I use `reinterpret_cast` to cast the `Dog*` to `Bird*`, the compiler does not complain, and it seems that I can use this pointer to call `Bird`'s member function, `Fly()`. Is this okay?

A. Again, definitely not. `reinterpret_cast` changes only the interpretation of the pointer; it does not change the object being pointed to (which is still a `Dog`). Calling a `Fly()` function on a `Dog` object will not give the results you are looking for, and it could possibly cause an application failure.

Q. I have a `Derived` object being pointed to by an `objBase` that is a `Base*`. I am sure that `objBase` points to a `Derived` object, so do I really need to use `dynamic_cast`?

A. Because you are sure that the object being pointed to is a `Derived` type, you can improve runtime performance by using `static_cast`.

Q. C++ provides casting operators, but I am advised to avoid using them as much as possible. Why is that?

A. Casting operators are useful when integrating legacy code, but you don't need them in well-programmed, modern C++ applications in most cases.

## Workshop

The workshop contains quiz questions to help solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain you understand the answers before going to the next lesson.

## Quiz

- 1. You have a base class object pointer `objBase`. What cast would you use to determine whether it is a `Derived1` type or a `Derived2` type?
- 2. You have a `const` reference to an object and have tried calling a public member function that you wrote. The compiler does not allow this because the function in question is not a `const` member. Would you correct the function, or would you use `const_cast`?
- 3. True or false: `reinterpret_cast` should be used only when `static_cast` does not work and the cast is known to be required and safe.
- 4. True or false: Many instances of `static_cast`-based conversions, especially between simple data types, would be performed automatically by a good C++ compiler.

## Exercises

- 1. BUG BUSTERS: What is the problem in the following code?

```
void DoSomething(Base* objBase)
{
    Derived* objDer = dynamic_cast <Derived*> (objBase);
    objDer->DerivedClassMethod();
}
```

- 2. You have a pointer objFish that points to an object of class Tuna:

```
Fish* objFish = new Tuna;
Tuna* objTuna = <what cast?>objFish;
```

What cast would you use to get a pointer Tuna* to point to this object of type Tuna? Demonstrate using code.

## Lesson 14. An Introduction to Macros and Templates

By now, you should have a solid understanding of basic C++ syntax. You are poised to learn language features that help you program C++ applications efficiently.

In this lesson, you learn

- An introduction to the preprocessor
- The `#define` keyword and macros
- An introduction to templates
- How to write template functions and classes
- The difference between macros and templates
- How to use `static_assert` to perform compile-time checks

### The Preprocessor and the Compiler

Lesson 2, “The Anatomy of a C++ Program,” introduced the preprocessor. The preprocessor, as the name indicates, runs before the compiler does. In other words, you use the preprocessor to influence what is compiled using preprocessor directives. These directives start with a # sign. For example:

```
// instruct preprocessor to insert contents of iostream here
#include <iostream>
```

```
// define a macro constant
#define ARRAY_LENGTH 25
int numbers[ARRAY_LENGTH]; // array of 25 integers
```

```
// define a macro function
#define SQUARE(x) ((x) * (x))
const int twentyFive = SQUARE(5);
```

This lesson focuses on two types of preprocessor directives shown in the code snippet above: one using `#define` to define a constant and another using `#define` to define a macro function. The directives instruct the preprocessor to replace every instance of the macro (`ARRAY_LENGTH` or `SQUARE`) with the value it defines.

### Note

Macros execute text substitution. The preprocessor does nothing intelligent. It simply replaces the identifier with other text—without validating the

### Using the Macro #define to Define Constants

The syntax you use with #define to compose a constant is simple:

```
#define identifier replacement-text
```

For example, you define the constant ARRAY_LENGTH to be substituted with 25 as follows:

```
#define ARRAY_LENGTH 25
```

This identifier is now replaced by 25 wherever the preprocessor encounters the text ARRAY_LENGTH:

```
int numbers[ARRAY_LENGTH];
double radiuses[ARRAY_LENGTH];
std::string names[ARRAY_LENGTH];
```

After the preprocessor runs, the code above is visible to the compiler as follows:

```
int numbers[25]; // an array of 25 integers
double radiuses[25]; // an array of 25 doubles
std::string names[25]; // an array of 25 std::strings
```

The replacement is applicable to every section of your code, including a for loop such as this one:

```
for(int index = 0; index < ARRAY_LENGTH; ++index)
    numbers[index] = index;
```

This for loop is visible to the compiler as

```
for(int index = 0; index < 25; ++index)
    numbers[index] = index;
```

To see exactly how such a macro works, review Listing 14.1.

### Input

### Listing 14.1 Declaring and Using Macros That Define Constants

```
0: #include <iostream>
1: #include<string>
2: using namespace std;
3:
4: #define ARRAY_LENGTH 25
5: #define PI 3.1416
6: #define MY_DOUBLE double
7: #define FAV_WHISKY "Jack Daniels"
8:
9: int main()
10: {
11:     int numbers [ARRAY_LENGTH] = {0};
12:     cout << "Array's length: " << sizeof(numbers) / sizeof(int) << endl
13:
14:     cout << "Enter a radius: ";
15:     MY_DOUBLE radius = 0;
16:     cin >> radius;
17:     cout << "Area is: " << PI * radius * radius << endl;
18:
19:     string favoriteWhisky (FAV_WHISKY);
20:     cout << "My favorite drink is: " << FAV_WHISKY << endl;
21:
22:     return 0;
23: }
```

### Output

Array's length: 25
Enter a radius: 2.1569
Area is: 14.6154
My favorite drink is: Jack Daniels

### Analysis

ARRAY_LENGTH, PI, MY_DOUBLE, and FAV_WHISKY are the four macro constants defined in Lines 4 through 7, respectively. As you can see, ARRAY_LENGTH is used in defining the length of an array at Line 11, which has been confirmed indirectly by using the operator sizeof() in Line 12. MY_DOUBLE is used to declare the variable radius of type double in Line 15, and PI is used to calculate the area of the circle in Line 17. Finally, FAV_WHISKY is used to initialize a std::string object in Line 19 and is directly used in the cout statement in Line 20. All these instances show how the preprocessor simply makes a text replacement.
This simple text replacement by the preprocessor illustrated in Listing 14.1 has drawbacks.

### Tip

In executing text substitutions, the preprocessor does not check for the correctness of the substitution (but the compiler always does). You could define FAV_WHISKY in Line 7 in Listing 14.1 like this:
