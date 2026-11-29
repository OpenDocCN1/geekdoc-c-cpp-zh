
Following is an example, which makes use of inline function to return max of two numbers:

```
#include <iostream>

using namespace std;

inline int Max(int x, int y) {
    return (x > y)? x : y;
}

// Main function for the program
int main() {
    cout << "Max (20,10): " << Max(20,10) << endl;
    cout << "Max (0,200): " << Max(0,200) << endl;
    cout << "Max (100,1010): " << Max(100,1010) << endl;
    
    return 0;
}
```

When the above code is compiled and executed, it produces the following result:

```
Max (20,10): 20
Max (0,200): 200
Max (100,1010): 1010
```

## Dynamic Allocation of Memory in Free Store or Heap

An object refers to fundamental data types, user defined types such as structure, union, class objects and so on representing data. Objects declared without using pointer notation in a straightforward manner such as int a, account b etc. are called static objects. They exist till the program execution remains within the scope of the object. The object is lost as soon as the program execution goes out of its scope. For instance, we know that the scope of a variable is local to the block in which it is declared. Therefore, it cannot be called back afterwards.

C++ provides two operators as given below for dynamic allocation of memory.

- new for allocation of memory
- delete for deleting the allocated memory space

The new and delete can be used only in conjunction with pointer types. With operator new, objects can be created just when needed and memory allocated in the heap or what is known as free store. When the program execution reaches the statement, they will be created. The objects created with new can be deleted only with delete. These operators are also called free store operators to indicate that they allocate and deallocate memory on the free store just when needed. These two operators give more flexibility to the programmer to allocate at any time and delete at will. The objects will not be lost when they go out of scope. They have to be specifically deleted, pending which the garbage collector, if any will deallocate the space after making sure that it is no longer required. We can allocate memory dynamically as given below:

```
float * float_var ;
```

```
float_var = new float ;
```

The above two statements together allocate space dynamically for the variable float_var of type float. Such a concept can also be extended to objects and other data types.

We can also combine the two statements into one as given below:

```
float * float_var = new float ;
```

This is about declaration. Once a float variable is declared as above, we can assign initial values as given below:

```
*float_var = 20.0f ;
```

Even this can be combined with the previous statements as given below:

```
float * float_var = new float (20.0f) ;
```

Thus the memory space for float variable has been created using the operator new and initial values assigned. To delete the above variable we can declare as follows:

```
delete float_var ;
```

We can also declare arrays using the new operator as given below:

```
float * array ;
```

```
array = new float [3] ;
```

To delete an array we declare as follows:

```
delete [] array;
```

We will look at usage of new for objects later.

## THEORY

![](img/a731e61117de9fb6458a81831effc8ca_107_0.png)

## TECHNIQUE 4

### UNDERSTAND THE FUNCTION SYNTAX

Before call a function, first declare it using *void*. After declaring a function *starfunction*, define arguments on it using *function body*. When defining of a function is completed, call it anywhere using its name and a semicolon, like: *starfunction();*

- We already practice this technique
- This technique would not be suitable for our operation
- We practiced this in the past and need to jumpstart
- We should implement this technique

![](img/a731e61117de9fb6458a81831effc8ca_107_1.png)

## TECHNIQUE 5

### CONSIDER THE FUNCTION FORMAL PARAMETER(S)

The formal parameter(s) is define in the function header as oppose to the actual parameter which is used to call the function. The formal parameter will list the data type and the variable name. Decide if the function takes any parameters; if they're not needed don't add them. Decided what data types should be used in the parameters and how many parameters is needed.

- We already practice this technique
- This technique would not be suitable for our operation
- We practiced this in the past and need to jumpstart
- We should implement this technique

## TECHNIQUE 6

### CREATE THE FUNCTION HEADING

The function heading is the combination of the function type, name, and parameter, all together in a specific format for C++.

- We already practice this technique
- This technique would not be suitable for our operation
- We practiced this in the past and need to jumpstart
- We should implement this technique

## SUMMARY

- A function is a group of statements that together perform a task. Every C++ program has at least one function, which is main (), and all the most trivial programs can define additional functions.
- A function declaration tells the compiler about a function name and how to call the function. The actual body of the function can be defined separately.
- Functions are used to provide modularity to a program. Creating an application using function makes it easier to understand, edit, check errors etc.
- Pointer is flexible because it points to the first memory location storing a constant or variable. It can be of any type and size.

## KNOWLEDGE CHECK

- 1. The signature of a function is its .....?
  - a. Function code
  - b. Prototype
  - c. Call
  - d. Parameter list

- 2. What is true about inline functions?
  - a. It’s a compulsion on the compiler to make function inline
  - b. It’s a request to the compiler to make the function inline
  - c. It’s the indication to the compiler that the function is recursive
  - d. It’s the indication to the compiler that the function is member function

- 3. Which member function of class cannot modify its objects attributes?
  - a. friend functions
  - b. Private member functions
  - c. Constant member functions
  - d. static member functions

- 4. Which of the following parameter passing mechanism is/are supported by C++ but not in C?
  - a. Pass by value
  - b. Pass by reference
  - c. Pass by value result
  - d. All of the above

- 5. **Which of the following type of function is an ideal candidate for being declared inline?**
  - a. A function that is small and is not called frequently
  - b. A function that is small and is called frequently
  - c. A function that is not small and is not called frequently
  - d. A function that is not small and is called frequently

- 6. **One of the disadvantage of pass by reference is that the called function may inadvertently corrupt the called data. This is avoided by?**
  - a. passing pointers
  - b. declaring the formal parameters constant
  - c. declaring the actual parameters constant
  - d. all of above

- 7. **The library function exit() causes an exit from ?**
  - a. The loop in which it occurs
  - b. The block in which it occurs
  - c. The function in which it occurs
  - d. The program in which it occurs

- 8. **The getche() library function**
  - a. returns a character when any key is pressed
  - b. returns a character when ENTER is pressed
  - c. displays a character on the screen when any key is pressed
  - d. does not display a character on the screen

- 9. **When an argument is passed by reference**
  - a. a variable is created in function to hold the argument value
  - b. the function cannot access the argument value
  - c. a temporary variable is created in the calling program to hold arguments value
  - d. None of these

- 10. **Overloaded function**
  - a. are a group of functions, with the same value
  - b. all have the same number and types of arguments
  - c. make life simpler for programmers
  - d. may fail unexpectedly due to stress

## PRACTICE
