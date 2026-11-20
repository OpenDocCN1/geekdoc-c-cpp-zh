
The first expression in the `for` loop condition declares the interior pointer, `pstrings`, and initializes it with the address of the first element in the `strings` array. The second expression determines whether the `for` loop continues:

```
pstrings < strings + strings->Length
```

As long as `pstrings` contains the address of a valid array element, the difference between the address in `pstrings` and the address of the first element in the array is less than the number of elements in the array, given by the expression `strings->Length`. Thus, when this difference equals the length of the array, the loop ends. You can see from the output that everything works as expected.

The most frequent use of an interior pointer is referencing objects that are part of a CLR heap object, and you'll see more about this later in the book.

## SUMMARY

You are now familiar with all of the basic types of values in C++, how to create and use arrays of those types, and how to create and use pointers. You have also been introduced to the idea of a reference. However, we have not exhausted all of these topics. I'll come back to the topics of arrays, pointers, and references later in this book.

The pointer mechanism is sometimes a bit confusing because it can operate at different levels within the same program. Sometimes it is operating as an address, and at other times it can be operating with the value stored at an address. It's very important that you feel at ease with the way pointers are used, so if you find that they are in any way unclear, try them out with a few examples of your own until you feel confident about applying them.

## EXERCISES

You can download the source code for the examples in the book and the solutions to the following exercises from www.wrox.com.

- 1. Write a native C++ program that allows an unlimited number of values to be entered and stored in an array allocated in the free store. The program should then output the values, five to a line, followed by the average of the values entered. The initial array size should be five elements. The program should create a new array with five additional elements, when necessary, and copy values from the old array to the new.

- 2. Repeat the previous exercise but use pointer notation throughout instead of arrays.

- 3. Declare a character array, and initialize it to a suitable string. Use a loop to change every other character to uppercase.

Hint: In the ASCII character set, values for uppercase characters are 32 less than their lowercase counterparts.

- 4. Write a C++/CLI program that creates an array with a random number of elements of type int. The array should have from 10 to 20 elements. Set the array elements to random values between 100 and 1000. Output the elements, five to a line, in ascending sequence without sorting the array; for example, find the smallest element and output that, then the next smallest, and so on.

- 5. Write a C++/CLI program that will generate a random integer greater than 10,000. Output the integer and then output the digits in the integer in words. For example, if the integer generated were 345678, then the output should be:

```
The value is 345678
three four five six seven eight
```

- 6. Write a C++/CLI program that creates an array containing the following strings:

- "Madam I'm Adam."
- "Don't cry for me, Marge and Tina."
- "Lid off a daffodil."
- "Red lost soldier."
- "Cigar? Toss it in a can. It is so tragic."

The program should examine each string in turn, output the string, and indicate whether it is or is not a palindrome (that is, whether it is the same sequence of letters reading backward or forward, ignoring spaces and punctuation).

## WHAT YOU LEARNED IN THIS CHAPTER

| TOPIC | CONCEPT |
| :--- | :--- |
| Native C++ arrays | An array allows you to manage a number of variables of the same type using a single name. Each dimension of an array is defined between square brackets, following the array name in the declaration of the array. |
| Array dimensions | Each dimension of an array is indexed starting from zero. Thus, the fifth element of a one-dimensional array has the index value 4. |
| Initializing arrays | Arrays can be initialized by placing the initializing values between curly braces in the declaration. |
| Pointers | A pointer is a variable that contains the address of another variable. A pointer is declared as a 'pointer to type' and may only be assigned addresses of variables of the given type. |
| Pointers to const and const pointers | A pointer can point to a constant object. Such a pointer can be reassigned to another object. A pointer may also be defined as const, in which case it can't be reassigned. |
| References | A reference is an alias for another variable, and can be used in the same places as the variable it references. A reference must be initialized in its declaration. A reference can't be reassigned to another variable. |
| The sizeof operator | The operator sizeof returns the number of bytes occupied by the object specified as its argument. Its argument may be a variable or a type name between parentheses. |
| The new operator | The operator new allocates memory dynamically in the free store in a native C++ application. When memory has been assigned as requested, it returns a pointer to the beginning of the memory area provided. If memory cannot be assigned for any reason, an exception is thrown by default, causing the program to terminate. |
| The gcnew operator | In a CLR program, you allocate memory in the garbage-collected heap using the gcnew operator. |
| Reference class objects | Reference class objects in general, and String objects in particular, are always allocated on the CLR heap. |
| String class objects | You use String objects when working with strings in a CLR program. |
| CLR arrays | The CLR has its own array types with more functionality than native array types. CLR arrays are created on the CLR heap. |
| Tracking handles | A tracking handle is a form of pointer used to reference variables defined on the CLR heap. A tracking handle is automatically updated if what it refers to is relocated in the heap by the garbage collector. Variables that reference objects and arrays on the heap are always tracking handles. |
| Tracking references | A tracking reference is similar to a native reference, except that the address it contains is automatically updated if the object referenced is moved by the garbage collector. |
| Interior pointers | An interior pointer is a C++/CLI pointer type to which you can apply the same operation as a native pointer. |
| Modifying interior pointers | The address contained in an interior pointer can be modified using arithmetic operations and still maintain an address correctly, even when referring to something stored in the CLR heap. |

## Introducing Structure into Your Programs

### WHAT YOU WILL LEARN IN THIS CHAPTER:

- How to declare and write your own C++ functions
- How function arguments are defined and used
- How to pass arrays to and from a function
- What pass-by-value means
- How to pass pointers to functions
- How to use references as function arguments, and what pass-by-reference means
- How the `const` modifier affects function arguments
- How to return values from a function
- How to use recursion

Up to now, you haven't really been able to structure your program code in a modular fashion, because you have only been able to construct a program as a single function, `main()`; but you have been using library functions of various kinds as well as functions belonging to objects. Whenever you write a C++ program, you should have a modular structure in mind from the outset, and as you'll see, a good understanding of how to implement functions is essential to object-oriented programming in C++.

There's quite a lot to structuring your C++ programs, so to avoid indigestion, you won't try to swallow the whole thing in one gulp. After you have chewed over and gotten the full flavor of these morsels, you'll move on to the next chapter, where you will get further into the meat of the topic.
