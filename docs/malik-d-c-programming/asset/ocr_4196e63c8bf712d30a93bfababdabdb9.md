This statement creates a variable during program execution somewhere in memory and stores the address of the allocated memory in p. The allocated memory is accessed via pointer dereferencing—namely, *p. Similarly, the statement:

```
q = new char[16];
```

creates an array of 16 components of type char and stores the base address of the array in q.

Because a dynamic variable is unnamned, it cannot be accessed directly. It is accessed indirectly by the pointer returned by new. The following statements illustrate this concept:

```
int *p; //p is a pointer of type int
char *name; //name is a pointer of type char
string *str; //str is a pointer of type string
p = new int; //allocates memory of type int
//and stores the address of the
//allocated memory in p
*p = 28; //stores 28 in the allocated memory
name = new char[5]; //allocates memory for an array of
//five components of type char and
//stores the base address of the array
//in name
strcpy(name, "John"); //stores John in name
str = new string; //allocates memory of type string
//and stores the address of the
//allocated memory in str
*str = "Sunny Day"; //stores the string "Sunny Day" in
//the memory pointed to by str
```

> NOTE Recall that the operator new allocates memory space of a specific type and returns the address of the allocated memory space. However, if the operator new is unable to allocate the required memory space (for example, there is not enough memory space), then it throws a bad_alloc exception, and if this exception is not handled, it terminates the program with an error message. Exceptions are covered in detail in Chapter 14. This chapter also discusses bad_alloc exception.

# Operator delete

Suppose you have the following declaration:

```
int *p;
```

This statement declares p to be a pointer variable of type int. Next, consider the following statements:

```
p = new int; //line 1
*p = 54; //line 2
```