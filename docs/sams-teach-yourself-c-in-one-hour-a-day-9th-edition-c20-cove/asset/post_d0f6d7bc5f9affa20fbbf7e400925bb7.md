
13: int main()
14: {
15:     vector<int> myNums;
16:     myNums.push_back(501);
17:     myNums.push_back(-1);
18:     myNums.push_back(25);
19:     myNums.push_back(-35);
20:
21:     DisplayNums(myNums);
22:
23:     cout << "Sorting them in descending order" << endl;
24:
25:     sort (myNums.begin(), myNums.end(),
26:         [](int Num1, int Num2) { return Num2 < Num1; });
27:
28:     DisplayNums(myNums);
29:
30:     return 0;
31: }

## Output

501 -1 25 -35
Sorting them in descending order
501 25 -1 -35

## Analysis

The program contains integers pushed into a dynamic array provided by the C++ Standard Library in the form of std::vector in Lines 15 through 19. The function DisplayNums() uses the STL algorithm for each to iterate through the elements in the array and display the value of each one. In doing so, it uses a lambda function in Line 8. std::sort in Line 25 also uses a binary predicate (Line 26) in the form of a lambda function that returns true if the second number is smaller than the first, effectively sorting the collection in ascending order.

The syntax of a lambda function is the following:

```
[optional parameters](parameter list) { statements; }
```

### Note

> Predicates and their use in algorithms such as sort are discussed at length in Lesson 23, “STL Algorithms.” Listing 23.6 in particular is a code sample that uses a lambda function and a non-lambda variant in an algorithm, allowing you to compare the programming efficiency introduced by lambda functions.

## Summary

In this lesson, you learned the basics of modular programming. You learned how functions can help you structure your code better and how they can help you reuse algorithms you write. You learned that functions can take parameters and return values, parameters can have default values that the caller can override, and parameters can contain arguments passed by reference. You learned how to pass arrays, and you also learned how to program overloaded functions that have the same name and return type but different parameter lists.

Last but not the least, you got a sneak preview into what lambda functions are. Lambda functions change how C++ applications are programmed, especially with STL.

## Q&A

- **Q.** What happens if I program a recursive function that doesn't end?
  **A.** Program execution doesn't end. That might not be bad, per se, for there are `while(true)` and `for(;;)` loops that do the same thing; however, a recursive function call consumes more and more stack space, which is finite and runs out, eventually causing an application crash due to a stack overflow.

- **Q.** Why not inline every function? Doing so increases execution speed, right?
  **A.** The benefits of function inlining cannot be taken for granted. Inlining results in function code being inserted at the point where it's called, which causes code bloat.

- **Q.** Can I supply default parameter values to all parameters in a function?
  **A.** Yes, that is definitely possible and recommended when doing so makes sense.

- **Q.** I have two functions, both called `Area`. One takes a radius, and the other takes height. I want one to return `float` and the other to return `double`. Will this work?
  **A.** For function overloading to work, both functions with the same name must also have the same return type. In this case, your compiler will give you an error message as the name `Area` has been used twice in what it expects to be two functions with different names.

## Workshop

The Workshop provides quiz questions to help you solidify your understanding of the material covered and exercises to provide you with experience in using what you've learned. Try to answer the quiz and exercise questions before checking the answers in Appendix E and be certain that you understand the answers before continuing to the next lesson.

### Quiz

- 1. What is the scope of variables declared in a function's prototype?
- 2. What is the nature of the value passed to this function?

  `int Func(int &someNumber);`

- 3. You have a function that invokes itself. What is such a function called?

- 4. You have declared two functions, both with the same name and return type but different parameter lists. What are these called?

- 5. Does the stack pointer point to the top, middle, or bottom of the stack?

## Exercises

- 1. Write overloaded functions that calculate the volume of a sphere and of a cylinder. The formulas are as follows:

```
Volume of sphere = (4 * Pi * radius * radius * radius) / 3
Volume of a cylinder = Pi * radius * radius * height
```

- 2. Write a function that accepts an array of double as input.

- 3. BUG BUSTERS: What is wrong with the following code?

```
#include <iostream>
using namespace std;
const double Pi = 3.1416;

void Area(double radius, double result)
{
    result = Pi * radius * radius;
}

int main()
{
    cout << "Enter radius: ";
    double radius = 0;
    cin >> radius;

    double areaFetched = 0;
    Area(radius, areaFetched);

    cout << "The area is: " << areaFetched << endl;
    return 0;
}
```

- 4. BUG BUSTERS: What is wrong with the following function declaration?

```
double Area(double Pi = 3.14, double radius);
```

- 5. Write a function with return type void that still helps the caller calculate the area and circumference of a circle when the radius is supplied.

## Lesson 8. Pointers and References Explained

One of the biggest advantages of C++ is that it enables you to write high-level applications that are abstracted from the hardware as well as applications that work close to it. Indeed, C++ enables you to tweak the performance of an application on a bytes and bits level. Understanding how pointers and references work is one step toward being able to write programs that are effective in their consumption of system resources.

In this lesson, you find out

- What pointers are
- What the free store is
- How to use the operators `new` and `delete` to allocate and free memory
- How to write stable applications using pointers and dynamic allocation
- What references are
- Differences between pointers and references
- When to use pointers and when to use references

### What Is a Pointer?

A pointer is a variable that stores an address in memory. Just as a variable of type `int` is used to contain an integer value, a pointer variable is used to contain a memory address, as illustrated in Figure 8.1.

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_197_0.png)

Figure 8.1 Visualizing a pointer.

Thus, a pointer is a variable, and like all other variables, a pointer occupies space in memory (in the case of Figure 8.1, at address 0x101). What’s special about pointers is that the value contained in a pointer (in this case, 0x558) is interpreted as a memory address. So, a pointer is a special variable that *points to* a location in memory.

### Note

> Memory locations are typically addressed using *hexadecimal* notation. This is a number system with base 16—that is, a system featuring 16 distinct symbols from 0 to 9 followed by A through F. By convention, a hexadecimal number is prefixed with 0x. Thus, 0xA is hexadecimal for 10 in decimal, 0xF is hexadecimal for 15, and 0x10 is hexadecimal for 16. For more information, see Appendix A, “Working with Numbers: Binary and Hexadecimal.”

### Declaring a Pointer

As a variable, a pointer needs to be declared. You normally declare a pointer to point to a specific value type, such as `int`. This means that the address contained in the pointer points to a location in the memory that holds an integer. You can also declare a pointer to a block of memory of unspecified type (also called a `void` pointer).

Like every other variable, a pointer needs to be declared. A pointer declaration uses the following syntax:

```
PointerType* PointerVariableName;
```

As is the case with most other variables, unless you initialize a pointer, it will contain a random value. You don’t want a random memory address to be accessed, so you initialize a pointer to `NULL`. `NULL` is a value that can be checked against and one that cannot be a memory address:

```
PointerType* PointerVariableName = NULL; // initializing value
```

Thus, you could declare a pointer to an integer like this:

```
int* pointsToInt = NULL;
```

### Caution

> A pointer, like all other data types you have learned about, contains a junk value unless it has been initialized. This junk value is particularly dangerous in the case of a pointer because a pointer is expected to contain an address. Uninitialized pointers can result in a program accessing invalid memory locations, resulting in a crash.

### Determining the Address of a Variable by Using the Reference Operator (&)

Variables are tools that C++ provides for you to work with data in memory. This concept is explained in detail in Lesson 3, “Using Variables, Declaring Constants.”

If `varName` is a variable, `&varName` gives the address in memory where its value is placed. So, if you have declared an integer, using the syntax that you’re well acquainted with, such as
