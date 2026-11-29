
- 3.5. Have the previous program convert the ciphertext back to the plaintext to verify the encoding and decoding.

- 3.6. To make the ciphertext problem even more challenging, have your program randomly generate the cipher array instead of a hard-coded cost array. Effectively, this means placing a random character in each element of the array, but remember that you can’t substitute a letter for itself. So the first element can’t be A, and you can’t use the same letter for two substitutions—that is, if the first element is S, no other element can be S.

- 3.7. Write a program that is given an array of integers and determines the mode, which is the number that appears most frequently in the array.

- 3.8. Write a program that processes an array of student objects and determines the grade quartiles—that is, the grade one would need to score as well as or better than 25% of the students, 50% of the students, and 75% of the students.

- 3.9. Consider this modification of the sales array: Because salespeople come and go throughout the year, we are now marking months prior to a sales agent’s hiring, or after a sales agent’s last month, with a -1. Rewrite your highest sales average, or highest sales median, code to compensate.

## 4 SOLVING PROBLEMS WITH POINTERS AND DYNAMIC MEMORY

![](img/c6c9f30cfd237a8095f8d8c075510e72_100_0.png)

In this chapter, we'll learn to solve problems using pointers and dynamic memory, which will allow us to write flexible programs that can accommodate data sizes that are unknown until the program runs.

Pointers and dynamic memory allocation are “hard-core” programming. When you can write programs that grab blocks of memory on the fly, link them into useful structures, and clean up everything at the end so there is no residue, you’re not just someone who can do a little coding—you’re a programmer.

Because pointers are tricky, and because many popular languages, such as Java, appear to forgo the use of pointers, some fledgling programmers will convince themselves that they can skip this subject entirely. This is a mistake. Pointers and indirect memory access will always be used in advanced programming, even though they may be hidden by the mechanisms of a high-level language. Therefore, to truly think like a programmer, you have to be able to think your way through pointers and pointer-based problems.

Before we get down to solving pointer problems, though, we’re going to carefully examine all aspects of how pointers work, both on the surface and behind the scenes. This study provides two benefits. First, this knowledge will allow us to make the most effective use of pointers. Second, by dispelling the mysteries of pointers, we can employ them with confidence.

### Review of Pointer Fundamentals

As with topics covered in previous chapters, you should have had some exposure to basic pointer use, but to make sure we’re on the same page, here’s a quick review.

Pointers in C++ are indicated with an asterisk (*). Depending on the context, the asterisk indicates either that a pointer is being declared or that we mean the pointed-to memory, not the pointer itself. To declare a pointer, we place the asterisk between the type name and the identifier:

```
int * intPointer;
```

This declares the variable intPointer as a pointer to an int. Note that the asterisk binds with the identifier, not the type. In the following, variable1 is a pointer to an int, but variable2 is just an int:

```
int * variable1, variable2;
```

An ampersand in front of a variable acts as the address-of operator. So we could assign the address of variable2 to variable1 with:

```
variable1 = &variable2;
```

We can also assign the value of one pointer variable to another directly:

```
intPointer = variable1;
```

Perhaps most importantly, we can allocate memory during runtime that can be accessed only through a pointer. This is accomplished with the new operator:

```
double * doublePointer = new double;
```

Accessing the memory at the other end of the pointer is known as dereferencing and is accomplished with an asterisk to the left of a pointer identifier. Again, this is the same placement we would use for a pointer declaration. The context makes the meaning different. Here’s an example:

```
*doublePointer = 35.4;
double localDouble = *doublePointer;
```

We assign a value to the double allocated by the previous code before copying the value from this memory location to the variable localDouble. To deallocate memory allocated with new, once we no longer need it, we use the keyword delete:

```
delete doublePointer;
```

The mechanics of this process are described in detail in “Memory Matters” on page 85.

### Benefits of Pointers

Pointers give us abilities not available with static memory allocation and also provide new opportunities for efficient use of memory. The three main benefits of using pointers are:

- Runtime-sized data structures
- Resizable data structures
- Memory sharing

Let’s take a look at each of these in a bit more detail.

### Runtime-Sized Data Structures

By using pointers, we can make an array with a size determined at runtime, rather than having to choose the size before building our application. This saves us from having to choose between potentially running out of space in the array and making the array as large as could possibly be needed, thereby wasting much of the array space in the average case. We first saw runtime data sizing in “Deciding When to Use Arrays” on page 74. We’ll use this concept later in this chapter, in “Variable-Length Strings” on page 91.

### Resizable Data Structures

We can also make pointer-based data structures that grow or shrink during runtime as needed. The most basic resizable data structure is the linked list, which you may have already seen. Although the data in the structure can be accessed only in sequential order, the linked list always has just as many places for data as it has data itself, with no wasted space. Other, more elaborate pointer-based data structures, as you will see later, have orderings and “shapes” that can reflect the relationship of the underlying data better than an array can. Because of this, even though an array offers full random-access that no pointer-based structure offers, the retrieval operation (where we find the element in the structure that best meets a certain criterion) can be much faster with a pointer-based structure. We’ll use this benefit later in this chapter to create a data structure for student records that grows as needed.

### Memory Sharing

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

In this code, the formal parameter x is not a copy of the argument number, rather, it is a reference to the memory where number is stored. Therefore, when x is changed, the memory space for number is changed, and the output at the end of the code snippet is 10. Reference parameters can be used as a mechanism to send values out of a function, as shown in this example. More broadly, reference parameters allow the called function and the calling function to share the same memory, thus lowering overhead. If a variable being passed as a parameter occupies a kilobyte of memory, passing the variable as a reference means copying a 32- or 64-bit pointer instead of the kilobyte. We can signal that we are using a reference parameter for performance, not its output, by using the const keyword:

```
int anotherFunction(const int & x);
```

By prefixing the word const in the declaration of the reference parameter x, anotherFunction will receive a reference to the argument passed in the call but will be unable to modify the value in that argument, just like any other const parameter.

In general, we can use pointers in this way to allow different parts of a program, or different data structures within the program, to have access to the same data without the overhead of copying.

### When to Use Pointers

As we discussed with arrays, pointers have potential drawbacks and should be used only when appropriate. How do we know when pointer use is appropriate? Having just listed the benefits of pointers, we can say that pointers should be used only when we require one or more of their benefits. If your program needs a structure to hold an aggregate of data, but you can't accurately estimate
